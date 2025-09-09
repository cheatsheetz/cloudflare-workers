# Cloudflare Workers Cheat Sheet

Comprehensive guide for Cloudflare Workers, covering edge computing, Workers KV, Durable Objects, WebAssembly, and production-ready serverless patterns at the edge.

---

## Table of Contents
- [Basic Concepts](#basic-concepts)
- [Worker Development](#worker-development)
- [Workers KV](#workers-kv)
- [Durable Objects](#durable-objects)
- [WebAssembly Integration](#webassembly-integration)
- [Edge Computing Patterns](#edge-computing-patterns)
- [Performance Optimization](#performance-optimization)
- [Security & Authentication](#security--authentication)
- [Monitoring & Analytics](#monitoring--analytics)
- [Production Patterns](#production-patterns)

---

## Basic Concepts

| Concept | Description | Example |
|---------|-------------|---------|
| Worker | JavaScript code running at edge locations | HTTP request handler |
| Edge Runtime | V8 isolate execution environment | ~0ms cold start globally |
| Workers KV | Global key-value storage | Distributed edge caching |
| Durable Objects | Stateful serverless objects | Real-time collaboration |
| WebAssembly | High-performance compiled code | CPU-intensive tasks |
| Cron Triggers | Scheduled worker execution | Background maintenance |

## Worker Development

### Basic Worker Structure
```javascript
// Basic HTTP request handler
addEventListener('fetch', event => {
  event.respondWith(handleRequest(event.request));
});

async function handleRequest(request) {
  const url = new URL(request.url);
  
  // CORS handling
  if (request.method === 'OPTIONS') {
    return handleCORS();
  }
  
  // Route handling
  switch (url.pathname) {
    case '/api/hello':
      return handleHello(request);
    case '/api/users':
      return handleUsers(request);
    default:
      return new Response('Not found', { status: 404 });
  }
}

async function handleHello(request) {
  const name = new URL(request.url).searchParams.get('name') || 'World';
  
  return new Response(JSON.stringify({
    message: `Hello, ${name}!`,
    timestamp: new Date().toISOString(),
    location: request.cf.colo // Cloudflare data center
  }), {
    headers: {
      'Content-Type': 'application/json',
      'Cache-Control': 'max-age=60'
    }
  });
}

function handleCORS() {
  return new Response(null, {
    status: 204,
    headers: {
      'Access-Control-Allow-Origin': '*',
      'Access-Control-Allow-Methods': 'GET, POST, PUT, DELETE',
      'Access-Control-Allow-Headers': 'Content-Type, Authorization'
    }
  });
}
```

### Modern ES Modules Syntax
```javascript
// Modern Worker with ES modules
export default {
  async fetch(request, env, ctx) {
    return await handleRequest(request, env, ctx);
  },

  async scheduled(controller, env, ctx) {
    // Handle cron trigger
    ctx.waitUntil(performScheduledTask());
    return new Response('OK');
  }
};

async function handleRequest(request, env, ctx) {
  const url = new URL(request.url);
  
  try {
    switch (url.pathname) {
      case '/api/data':
        return await handleData(request, env);
      case '/api/cache':
        return await handleCache(request, env);
      default:
        return new Response('Not Found', { status: 404 });
    }
  } catch (error) {
    console.error('Worker error:', error);
    return new Response('Internal Server Error', { status: 500 });
  }
}
```

### Request/Response Handling
```javascript
async function handlePOSTRequest(request, env) {
  // Parse JSON body
  const contentType = request.headers.get('Content-Type');
  
  let body;
  if (contentType?.includes('application/json')) {
    body = await request.json();
  } else if (contentType?.includes('application/x-www-form-urlencoded')) {
    const formData = await request.formData();
    body = Object.fromEntries(formData);
  } else {
    body = await request.text();
  }
  
  // Validate request
  if (!body.email || !body.name) {
    return new Response(JSON.stringify({
      error: 'Missing required fields: email, name'
    }), {
      status: 400,
      headers: { 'Content-Type': 'application/json' }
    });
  }
  
  // Process data
  const result = await processUserData(body, env);
  
  return new Response(JSON.stringify(result), {
    status: 201,
    headers: {
      'Content-Type': 'application/json',
      'Location': `/api/users/${result.id}`
    }
  });
}

// Handle different HTTP methods
async function handleUsers(request, env) {
  const url = new URL(request.url);
  const userId = url.pathname.split('/')[3];
  
  switch (request.method) {
    case 'GET':
      if (userId) {
        return await getUser(userId, env);
      } else {
        return await getUsers(url.searchParams, env);
      }
    
    case 'POST':
      return await createUser(request, env);
    
    case 'PUT':
      return await updateUser(userId, request, env);
    
    case 'DELETE':
      return await deleteUser(userId, env);
    
    default:
      return new Response('Method Not Allowed', { status: 405 });
  }
}
```

## Workers KV

### Basic KV Operations
```javascript
// Store data in KV
async function storeUserProfile(userId, profile, env) {
  const key = `user:${userId}`;
  
  await env.USER_PROFILES.put(key, JSON.stringify(profile), {
    expirationTtl: 86400, // 24 hours
    metadata: {
      created: Date.now(),
      version: '1.0'
    }
  });
  
  return { success: true, key };
}

// Retrieve data from KV
async function getUserProfile(userId, env) {
  const key = `user:${userId}`;
  
  const value = await env.USER_PROFILES.get(key, { type: 'json' });
  
  if (!value) {
    return new Response('User not found', { status: 404 });
  }
  
  return new Response(JSON.stringify(value), {
    headers: { 'Content-Type': 'application/json' }
  });
}

// List keys with prefix
async function listUserProfiles(env, cursor = null, limit = 100) {
  const listOptions = {
    prefix: 'user:',
    limit: limit
  };
  
  if (cursor) {
    listOptions.cursor = cursor;
  }
  
  const result = await env.USER_PROFILES.list(listOptions);
  
  return {
    keys: result.keys,
    listComplete: result.list_complete,
    cursor: result.cursor
  };
}

// Atomic operations with metadata
async function updateUserProfileWithVersion(userId, updates, env) {
  const key = `user:${userId}`;
  
  // Get current data with metadata
  const current = await env.USER_PROFILES.getWithMetadata(key, { type: 'json' });
  
  if (!current.value) {
    return new Response('User not found', { status: 404 });
  }
  
  const currentVersion = current.metadata?.version || '1.0';
  const newVersion = incrementVersion(currentVersion);
  
  const updatedProfile = {
    ...current.value,
    ...updates,
    updatedAt: new Date().toISOString()
  };
  
  await env.USER_PROFILES.put(key, JSON.stringify(updatedProfile), {
    metadata: {
      version: newVersion,
      updatedAt: Date.now()
    }
  });
  
  return { success: true, version: newVersion };
}
```

### KV Caching Patterns
```javascript
// Cache with fallback
async function getCachedData(key, fetchFunction, env, cacheTtl = 3600) {
  // Try cache first
  const cached = await env.CACHE_KV.get(key, { type: 'json' });
  
  if (cached) {
    return {
      data: cached,
      source: 'cache'
    };
  }
  
  // Cache miss - fetch fresh data
  const freshData = await fetchFunction();
  
  // Store in cache
  await env.CACHE_KV.put(key, JSON.stringify(freshData), {
    expirationTtl: cacheTtl
  });
  
  return {
    data: freshData,
    source: 'origin'
  };
}

// Distributed cache invalidation
async function invalidateCache(pattern, env) {
  const keys = [];
  let cursor = null;
  
  do {
    const result = await env.CACHE_KV.list({
      prefix: pattern,
      cursor: cursor,
      limit: 1000
    });
    
    keys.push(...result.keys.map(k => k.name));
    cursor = result.cursor;
  } while (cursor);
  
  // Delete in batches
  const batchSize = 100;
  for (let i = 0; i < keys.length; i += batchSize) {
    const batch = keys.slice(i, i + batchSize);
    await Promise.all(
      batch.map(key => env.CACHE_KV.delete(key))
    );
  }
  
  return { invalidated: keys.length };
}
```

## Durable Objects

### Basic Durable Object
```javascript
// Durable Object class
export class CounterObject {
  constructor(state, env) {
    this.state = state;
    this.env = env;
    this.value = 0;
  }
  
  async fetch(request) {
    const url = new URL(request.url);
    
    switch (url.pathname) {
      case '/increment':
        return await this.increment();
      case '/decrement':
        return await this.decrement();
      case '/value':
        return await this.getValue();
      case '/reset':
        return await this.reset();
      default:
        return new Response('Not Found', { status: 404 });
    }
  }
  
  async increment() {
    this.value++;
    await this.state.storage.put('value', this.value);
    
    return new Response(JSON.stringify({ value: this.value }), {
      headers: { 'Content-Type': 'application/json' }
    });
  }
  
  async decrement() {
    this.value--;
    await this.state.storage.put('value', this.value);
    
    return new Response(JSON.stringify({ value: this.value }));
  }
  
  async getValue() {
    // Ensure we have the latest value from storage
    const stored = await this.state.storage.get('value');
    this.value = stored || 0;
    
    return new Response(JSON.stringify({ value: this.value }));
  }
  
  async reset() {
    this.value = 0;
    await this.state.storage.put('value', 0);
    
    return new Response(JSON.stringify({ value: this.value }));
  }
}

// Main Worker
export default {
  async fetch(request, env, ctx) {
    const url = new URL(request.url);
    
    if (url.pathname.startsWith('/counter/')) {
      const counterId = url.pathname.split('/')[2];
      const id = env.COUNTER.idFromName(counterId);
      const counter = env.COUNTER.get(id);
      
      // Forward request to Durable Object
      return await counter.fetch(request);
    }
    
    return new Response('Not Found', { status: 404 });
  }
};
```

### Real-time Chat with Durable Objects
```javascript
export class ChatRoom {
  constructor(state, env) {
    this.state = state;
    this.env = env;
    this.sessions = new Set();
    this.messages = [];
  }
  
  async fetch(request) {
    const url = new URL(request.url);
    const upgradeHeader = request.headers.get('Upgrade');
    
    if (upgradeHeader === 'websocket') {
      return this.handleWebSocket(request);
    }
    
    switch (url.pathname) {
      case '/messages':
        return this.getMessages();
      case '/send':
        return this.sendMessage(request);
      default:
        return new Response('Not Found', { status: 404 });
    }
  }
  
  async handleWebSocket(request) {
    const [client, server] = Object.values(new WebSocketPair());
    
    server.accept();
    this.sessions.add(server);
    
    // Load recent messages from storage
    const recentMessages = await this.loadRecentMessages();
    server.send(JSON.stringify({
      type: 'history',
      messages: recentMessages
    }));
    
    server.addEventListener('message', event => {
      try {
        const data = JSON.parse(event.data);
        this.handleMessage(data, server);
      } catch (error) {
        server.send(JSON.stringify({
          type: 'error',
          message: 'Invalid message format'
        }));
      }
    });
    
    server.addEventListener('close', () => {
      this.sessions.delete(server);
    });
    
    return new Response(null, {
      status: 101,
      webSocket: client
    });
  }
  
  async handleMessage(data, sender) {
    const message = {
      id: crypto.randomUUID(),
      type: data.type,
      content: data.content,
      userId: data.userId,
      username: data.username,
      timestamp: new Date().toISOString()
    };
    
    // Store message
    await this.storeMessage(message);
    
    // Broadcast to all connected clients
    this.broadcast(message, sender);
  }
  
  broadcast(message, excludeSession = null) {
    const messageString = JSON.stringify(message);
    
    for (const session of this.sessions) {
      if (session !== excludeSession && session.readyState === 1) {
        session.send(messageString);
      }
    }
  }
  
  async storeMessage(message) {
    // Store in memory
    this.messages.push(message);
    
    // Keep only last 100 messages in memory
    if (this.messages.length > 100) {
      this.messages = this.messages.slice(-100);
    }
    
    // Persist to storage
    const key = `message:${message.id}`;
    await this.state.storage.put(key, message);
  }
  
  async loadRecentMessages() {
    const messages = await this.state.storage.list({
      prefix: 'message:',
      limit: 50,
      reverse: true
    });
    
    return Array.from(messages.values()).reverse();
  }
}
```

## WebAssembly Integration

### Basic WebAssembly Module
```javascript
// WebAssembly image processing
export default {
  async fetch(request, env, ctx) {
    const url = new URL(request.url);
    
    if (url.pathname === '/process-image' && request.method === 'POST') {
      return await processImage(request, env);
    }
    
    return new Response('Not Found', { status: 404 });
  }
};

async function processImage(request, env) {
  try {
    // Get image data
    const imageBuffer = await request.arrayBuffer();
    
    // Initialize WebAssembly module
    const wasmModule = await WebAssembly.instantiate(env.IMAGE_PROCESSOR_WASM);
    const { exports } = wasmModule.instance;
    
    // Allocate memory for image data
    const imageSize = imageBuffer.byteLength;
    const imagePtr = exports.allocate(imageSize);
    
    // Copy image data to WASM memory
    const memory = new Uint8Array(exports.memory.buffer);
    memory.set(new Uint8Array(imageBuffer), imagePtr);
    
    // Process image (resize, filter, etc.)
    const processedPtr = exports.process_image(imagePtr, imageSize, 800, 600);
    const processedSize = exports.get_processed_size();
    
    // Copy processed image back
    const processedImage = memory.slice(processedPtr, processedPtr + processedSize);
    
    // Free allocated memory
    exports.free(imagePtr);
    exports.free(processedPtr);
    
    return new Response(processedImage, {
      headers: {
        'Content-Type': 'image/jpeg',
        'Cache-Control': 'max-age=3600'
      }
    });
    
  } catch (error) {
    console.error('Image processing error:', error);
    return new Response('Processing failed', { status: 500 });
  }
}
```

### WASM with Rust
```rust
// lib.rs - Rust WASM module for text processing
use wasm_bindgen::prelude::*;

#[wasm_bindgen]
extern "C" {
    fn log(s: &str);
}

#[wasm_bindgen]
pub fn process_text(input: &str) -> String {
    log("Processing text with Rust");
    
    // Perform CPU-intensive text processing
    let processed = input
        .lines()
        .map(|line| {
            // Complex text analysis
            analyze_sentiment(line)
        })
        .collect::<Vec<_>>()
        .join("\n");
    
    processed
}

fn analyze_sentiment(text: &str) -> String {
    // Simplified sentiment analysis
    let positive_words = ["good", "great", "awesome", "excellent"];
    let negative_words = ["bad", "terrible", "awful", "horrible"];
    
    let positive_count = positive_words.iter()
        .map(|word| text.matches(word).count())
        .sum::<usize>();
    
    let negative_count = negative_words.iter()
        .map(|word| text.matches(word).count())
        .sum::<usize>();
    
    let sentiment = if positive_count > negative_count {
        "positive"
    } else if negative_count > positive_count {
        "negative"
    } else {
        "neutral"
    };
    
    format!("{} [{}]", text, sentiment)
}
```

```javascript
// Using the Rust WASM module
import init, { process_text } from './pkg/text_processor.js';

export default {
  async fetch(request, env, ctx) {
    if (request.method === 'POST' && new URL(request.url).pathname === '/analyze') {
      return await analyzeText(request, env);
    }
    
    return new Response('Not Found', { status: 404 });
  }
};

async function analyzeText(request, env) {
  try {
    // Initialize WASM module
    await init(env.TEXT_PROCESSOR_WASM);
    
    const text = await request.text();
    const analyzedText = process_text(text);
    
    return new Response(JSON.stringify({
      original: text,
      analyzed: analyzedText,
      timestamp: new Date().toISOString()
    }), {
      headers: { 'Content-Type': 'application/json' }
    });
    
  } catch (error) {
    console.error('Text analysis error:', error);
    return new Response('Analysis failed', { status: 500 });
  }
}
```

## Edge Computing Patterns

### Geographic Routing
```javascript
export default {
  async fetch(request, env, ctx) {
    const country = request.cf.country;
    const continent = request.cf.continent;
    
    // Route based on location
    switch (continent) {
      case 'EU':
        return await handleEuropeanRequest(request, env);
      case 'NA':
        return await handleNorthAmericanRequest(request, env);
      case 'AS':
        return await handleAsianRequest(request, env);
      default:
        return await handleGlobalRequest(request, env);
    }
  }
};

async function handleEuropeanRequest(request, env) {
  // GDPR compliance, EU data centers
  const response = await fetch('https://eu-api.example.com' + new URL(request.url).pathname, {
    method: request.method,
    headers: request.headers,
    body: request.body
  });
  
  // Add GDPR headers
  const modifiedResponse = new Response(response.body, response);
  modifiedResponse.headers.set('Data-Region', 'EU');
  modifiedResponse.headers.set('GDPR-Compliant', 'true');
  
  return modifiedResponse;
}

// A/B testing based on location
async function handleGlobalRequest(request, env) {
  const testGroup = getTestGroup(request);
  
  const apiEndpoint = testGroup === 'A' ? 
    'https://api-v1.example.com' : 
    'https://api-v2.example.com';
  
  const response = await fetch(apiEndpoint + new URL(request.url).pathname, {
    method: request.method,
    headers: request.headers,
    body: request.body
  });
  
  // Track experiment
  ctx.waitUntil(trackExperiment(testGroup, request.cf.country, response.status));
  
  return response;
}

function getTestGroup(request) {
  // Deterministic A/B testing based on IP hash
  const ip = request.headers.get('CF-Connecting-IP');
  const hash = Array.from(ip).reduce((a, b) => a + b.charCodeAt(0), 0);
  return hash % 2 === 0 ? 'A' : 'B';
}
```

### Edge Caching and Optimization
```javascript
export default {
  async fetch(request, env, ctx) {
    const cache = caches.default;
    const url = new URL(request.url);
    
    // Custom cache key
    const cacheKey = new Request(url.toString(), request);
    
    // Check cache first
    let response = await cache.match(cacheKey);
    
    if (!response) {
      // Cache miss - fetch from origin
      response = await fetchFromOrigin(request);
      
      // Cache based on content type
      if (shouldCache(response)) {
        const cachedResponse = new Response(response.body, response);
        cachedResponse.headers.set('Cache-Control', getCacheControl(url.pathname));
        
        ctx.waitUntil(cache.put(cacheKey, cachedResponse.clone()));
      }
    }
    
    // Add edge headers
    const finalResponse = new Response(response.body, response);
    finalResponse.headers.set('CF-Cache-Status', response.headers.get('CF-Cache-Status') || 'DYNAMIC');
    finalResponse.headers.set('X-Edge-Location', request.cf.colo);
    
    return finalResponse;
  }
};

async function fetchFromOrigin(request) {
  // Transform request for origin
  const originRequest = new Request(request.url.replace('edge.', ''), {
    method: request.method,
    headers: request.headers,
    body: request.body
  });
  
  return await fetch(originRequest);
}

function shouldCache(response) {
  const contentType = response.headers.get('Content-Type');
  return (
    response.status === 200 &&
    (contentType?.includes('application/json') ||
     contentType?.includes('text/html') ||
     contentType?.includes('image/'))
  );
}

function getCacheControl(pathname) {
  if (pathname.includes('/api/')) {
    return 'max-age=300'; // 5 minutes for API
  } else if (pathname.includes('/static/')) {
    return 'max-age=86400'; // 24 hours for static assets
  } else {
    return 'max-age=60'; // 1 minute for dynamic content
  }
}
```

## Performance Optimization

### Request/Response Streaming
```javascript
export default {
  async fetch(request, env, ctx) {
    const url = new URL(request.url);
    
    if (url.pathname === '/stream') {
      return handleStreamingResponse();
    }
    
    return new Response('Not Found', { status: 404 });
  }
};

function handleStreamingResponse() {
  const encoder = new TextEncoder();
  
  const readable = new ReadableStream({
    start(controller) {
      // Send immediate response
      controller.enqueue(encoder.encode('data: {"type": "start"}\n\n'));
      
      // Simulate streaming data
      let count = 0;
      const interval = setInterval(() => {
        if (count >= 10) {
          controller.enqueue(encoder.encode('data: {"type": "end"}\n\n'));
          controller.close();
          clearInterval(interval);
          return;
        }
        
        const data = JSON.stringify({
          type: 'data',
          count: count++,
          timestamp: Date.now()
        });
        
        controller.enqueue(encoder.encode(`data: ${data}\n\n`));
      }, 100);
    }
  });
  
  return new Response(readable, {
    headers: {
      'Content-Type': 'text/event-stream',
      'Cache-Control': 'no-cache',
      'Connection': 'keep-alive'
    }
  });
}

// Transform streaming responses
async function transformStream(request) {
  const response = await fetch(request);
  
  if (!response.body) {
    return response;
  }
  
  const transformer = new TransformStream({
    transform(chunk, controller) {
      // Process each chunk
      const text = new TextDecoder().decode(chunk);
      const transformedText = text.toUpperCase(); // Example transformation
      
      controller.enqueue(new TextEncoder().encode(transformedText));
    }
  });
  
  return new Response(
    response.body.pipeThrough(transformer),
    {
      headers: response.headers,
      status: response.status
    }
  );
}
```

### Batch Processing
```javascript
// Efficient batch operations
async function processBatch(items, batchSize = 10) {
  const results = [];
  
  for (let i = 0; i < items.length; i += batchSize) {
    const batch = items.slice(i, i + batchSize);
    
    // Process batch in parallel
    const batchResults = await Promise.all(
      batch.map(item => processItem(item))
    );
    
    results.push(...batchResults);
    
    // Small delay between batches to avoid overwhelming
    if (i + batchSize < items.length) {
      await new Promise(resolve => setTimeout(resolve, 10));
    }
  }
  
  return results;
}

async function processItem(item) {
  // Simulate processing
  return {
    id: item.id,
    processed: true,
    timestamp: Date.now()
  };
}

export default {
  async fetch(request, env, ctx) {
    if (request.method === 'POST' && new URL(request.url).pathname === '/batch') {
      const { items } = await request.json();
      
      const results = await processBatch(items);
      
      return new Response(JSON.stringify({
        processed: results.length,
        results: results
      }), {
        headers: { 'Content-Type': 'application/json' }
      });
    }
    
    return new Response('Not Found', { status: 404 });
  }
};
```

## Security & Authentication

### JWT Authentication
```javascript
import { SignJWT, jwtVerify } from 'jose';

const JWT_SECRET = new TextEncoder().encode(process.env.JWT_SECRET || 'your-secret-key');

async function createJWT(payload, expiresIn = '24h') {
  return await new SignJWT(payload)
    .setProtectedHeader({ alg: 'HS256' })
    .setIssuedAt()
    .setExpirationTime(expiresIn)
    .sign(JWT_SECRET);
}

async function verifyJWT(token) {
  try {
    const { payload } = await jwtVerify(token, JWT_SECRET);
    return payload;
  } catch (error) {
    throw new Error('Invalid token');
  }
}

async function authenticate(request) {
  const authHeader = request.headers.get('Authorization');
  
  if (!authHeader || !authHeader.startsWith('Bearer ')) {
    throw new Error('Missing or invalid authorization header');
  }
  
  const token = authHeader.slice(7);
  return await verifyJWT(token);
}

export default {
  async fetch(request, env, ctx) {
    const url = new URL(request.url);
    
    // Public endpoints
    if (url.pathname === '/login') {
      return handleLogin(request, env);
    }
    
    // Protected endpoints
    try {
      const user = await authenticate(request);
      request.user = user;
      
      switch (url.pathname) {
        case '/profile':
          return handleProfile(request, env);
        case '/admin':
          return handleAdmin(request, env);
        default:
          return new Response('Not Found', { status: 404 });
      }
    } catch (error) {
      return new Response(JSON.stringify({
        error: 'Unauthorized',
        message: error.message
      }), {
        status: 401,
        headers: { 'Content-Type': 'application/json' }
      });
    }
  }
};

async function handleLogin(request, env) {
  const { email, password } = await request.json();
  
  // Validate credentials (implement your logic)
  const user = await validateUser(email, password, env);
  
  if (!user) {
    return new Response(JSON.stringify({
      error: 'Invalid credentials'
    }), {
      status: 401,
      headers: { 'Content-Type': 'application/json' }
    });
  }
  
  const token = await createJWT({
    userId: user.id,
    email: user.email,
    role: user.role
  });
  
  return new Response(JSON.stringify({
    token,
    user: {
      id: user.id,
      email: user.email,
      role: user.role
    }
  }), {
    headers: { 'Content-Type': 'application/json' }
  });
}
```

### Rate Limiting
```javascript
class RateLimiter {
  constructor(limit = 100, windowMs = 60000) {
    this.limit = limit;
    this.windowMs = windowMs;
  }
  
  async isAllowed(key, env) {
    const now = Date.now();
    const windowStart = now - this.windowMs;
    
    // Get current count from KV
    const current = await env.RATE_LIMIT.get(key, { type: 'json' });
    
    if (!current) {
      // First request in window
      await env.RATE_LIMIT.put(key, JSON.stringify({
        count: 1,
        resetTime: now + this.windowMs
      }), {
        expirationTtl: Math.ceil(this.windowMs / 1000)
      });
      
      return { allowed: true, remaining: this.limit - 1 };
    }
    
    if (now > current.resetTime) {
      // Window has expired, reset
      await env.RATE_LIMIT.put(key, JSON.stringify({
        count: 1,
        resetTime: now + this.windowMs
      }), {
        expirationTtl: Math.ceil(this.windowMs / 1000)
      });
      
      return { allowed: true, remaining: this.limit - 1 };
    }
    
    if (current.count >= this.limit) {
      // Rate limit exceeded
      return {
        allowed: false,
        remaining: 0,
        resetTime: current.resetTime
      };
    }
    
    // Increment count
    await env.RATE_LIMIT.put(key, JSON.stringify({
      count: current.count + 1,
      resetTime: current.resetTime
    }), {
      expirationTtl: Math.ceil((current.resetTime - now) / 1000)
    });
    
    return {
      allowed: true,
      remaining: this.limit - current.count - 1
    };
  }
}

const rateLimiter = new RateLimiter(100, 60000); // 100 requests per minute

export default {
  async fetch(request, env, ctx) {
    const clientIP = request.headers.get('CF-Connecting-IP');
    const rateLimitKey = `rate_limit:${clientIP}`;
    
    const { allowed, remaining, resetTime } = await rateLimiter.isAllowed(rateLimitKey, env);
    
    if (!allowed) {
      return new Response(JSON.stringify({
        error: 'Rate limit exceeded',
        resetTime: resetTime
      }), {
        status: 429,
        headers: {
          'Content-Type': 'application/json',
          'X-RateLimit-Limit': '100',
          'X-RateLimit-Remaining': '0',
          'X-RateLimit-Reset': Math.ceil(resetTime / 1000).toString(),
          'Retry-After': Math.ceil((resetTime - Date.now()) / 1000).toString()
        }
      });
    }
    
    // Process request
    const response = await handleRequest(request, env);
    
    // Add rate limit headers
    response.headers.set('X-RateLimit-Limit', '100');
    response.headers.set('X-RateLimit-Remaining', remaining.toString());
    
    return response;
  }
};
```

## Monitoring & Analytics

### Custom Analytics
```javascript
export default {
  async fetch(request, env, ctx) {
    const startTime = Date.now();
    
    // Process request
    const response = await handleRequest(request, env);
    
    // Track analytics asynchronously
    ctx.waitUntil(trackRequest(request, response, startTime, env));
    
    return response;
  }
};

async function trackRequest(request, response, startTime, env) {
  const endTime = Date.now();
  const duration = endTime - startTime;
  
  const analytics = {
    timestamp: new Date().toISOString(),
    method: request.method,
    url: request.url,
    userAgent: request.headers.get('User-Agent'),
    referer: request.headers.get('Referer'),
    country: request.cf.country,
    city: request.cf.city,
    colo: request.cf.colo,
    statusCode: response.status,
    duration: duration,
    responseSize: response.headers.get('Content-Length') || 0
  };
  
  // Store in KV for later processing
  const key = `analytics:${Date.now()}:${Math.random().toString(36).substr(2, 9)}`;
  await env.ANALYTICS.put(key, JSON.stringify(analytics), {
    expirationTtl: 86400 * 7 // 7 days
  });
  
  // Send to external analytics service
  if (env.ANALYTICS_WEBHOOK) {
    try {
      await fetch(env.ANALYTICS_WEBHOOK, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(analytics)
      });
    } catch (error) {
      console.error('Failed to send analytics:', error);
    }
  }
}

// Scheduled worker to process analytics
export default {
  async scheduled(controller, env, ctx) {
    await processAnalytics(env);
  }
};

async function processAnalytics(env) {
  const yesterday = new Date();
  yesterday.setDate(yesterday.getDate() - 1);
  
  // Process analytics data
  const analytics = await collectAnalytics(yesterday, env);
  const summary = aggregateAnalytics(analytics);
  
  // Store summary
  const summaryKey = `summary:${yesterday.toISOString().split('T')[0]}`;
  await env.ANALYTICS.put(summaryKey, JSON.stringify(summary));
  
  console.log('Analytics processed:', summary);
}
```

## Production Patterns

### Circuit Breaker for External Services
```javascript
class CircuitBreaker {
  constructor(threshold = 5, timeout = 60000, monitor = console.log) {
    this.threshold = threshold;
    this.timeout = timeout;
    this.monitor = monitor;
    this.failures = 0;
    this.state = 'CLOSED'; // CLOSED, OPEN, HALF_OPEN
    this.nextAttempt = 0;
  }
  
  async call(fn, fallback = null) {
    if (this.state === 'OPEN') {
      if (Date.now() < this.nextAttempt) {
        this.monitor('Circuit breaker OPEN - using fallback');
        return fallback ? await fallback() : this.createErrorResponse();
      }
      this.state = 'HALF_OPEN';
      this.monitor('Circuit breaker HALF_OPEN - attempting request');
    }
    
    try {
      const result = await fn();
      this.onSuccess();
      return result;
    } catch (error) {
      this.onFailure(error);
      
      if (fallback && this.state === 'OPEN') {
        return await fallback();
      }
      
      throw error;
    }
  }
  
  onSuccess() {
    this.failures = 0;
    if (this.state === 'HALF_OPEN') {
      this.state = 'CLOSED';
      this.monitor('Circuit breaker CLOSED - service recovered');
    }
  }
  
  onFailure(error) {
    this.failures++;
    this.monitor(`Circuit breaker failure ${this.failures}/${this.threshold}:`, error.message);
    
    if (this.failures >= this.threshold) {
      this.state = 'OPEN';
      this.nextAttempt = Date.now() + this.timeout;
      this.monitor(`Circuit breaker OPENED - will retry after ${this.timeout}ms`);
    }
  }
  
  createErrorResponse() {
    return new Response(JSON.stringify({
      error: 'Service temporarily unavailable',
      type: 'circuit_breaker_open'
    }), {
      status: 503,
      headers: { 'Content-Type': 'application/json' }
    });
  }
}

const externalServiceBreaker = new CircuitBreaker(3, 30000);

export default {
  async fetch(request, env, ctx) {
    if (new URL(request.url).pathname === '/external-data') {
      return await externalServiceBreaker.call(
        () => fetchExternalData(request),
        () => getCachedData(request, env)
      );
    }
    
    return new Response('Not Found', { status: 404 });
  }
};

async function fetchExternalData(request) {
  const response = await fetch('https://external-api.example.com/data', {
    method: request.method,
    headers: request.headers,
    body: request.body
  });
  
  if (!response.ok) {
    throw new Error(`External service error: ${response.status}`);
  }
  
  return response;
}

async function getCachedData(request, env) {
  const cached = await env.CACHE.get('external-data-fallback');
  
  if (cached) {
    return new Response(cached, {
      headers: {
        'Content-Type': 'application/json',
        'X-Data-Source': 'cache-fallback'
      }
    });
  }
  
  return new Response(JSON.stringify({
    error: 'Service unavailable and no cached data',
    type: 'fallback_failed'
  }), {
    status: 503,
    headers: { 'Content-Type': 'application/json' }
  });
}
```

---

## Resources
- [Cloudflare Workers Documentation](https://developers.cloudflare.com/workers/)
- [Workers KV Documentation](https://developers.cloudflare.com/workers/runtime-apis/kv/)
- [Durable Objects Documentation](https://developers.cloudflare.com/workers/runtime-apis/durable-objects/)
- [WebAssembly in Workers](https://developers.cloudflare.com/workers/runtime-apis/webassembly/)

---
*Originally compiled from various sources. Contributions welcome!*