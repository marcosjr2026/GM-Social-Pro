# G&M Social Pro - AI Social Media Agency Platform

## Overview
AI-powered social media agency platform built with Node.js/Express. Serves a static landing page with pricing tiers ($497/$899/$1497) and stub API endpoints for auth, clients, content, social media, Stripe payments, and analytics.

## Project Architecture
- **Runtime**: Node.js 20 with Express
- **Frontend**: Static HTML with Tailwind CSS (CDN), served from `public/`
- **Backend**: Express server on port 5000
- **Entry point**: `server.js`

## Directory Structure
- `server.js` - Express server entry point
- `public/` - Static frontend assets (index.html)
- `routes/` - API route handlers (auth, clients, content, social, stripe, analytics)
- Root-level `.js` files (auth.js, clients.js, etc.) - Original route files (duplicated in routes/)

## Key Configuration
- Port: 5000 (bound to 0.0.0.0)
- Trust proxy enabled for Replit
- Helmet CSP disabled for compatibility
- CORS open for development
- Cache-Control: no-cache on static files

## Recent Changes
- 2026-02-23: Initial Replit setup - moved routes to routes/, index.html to public/, configured port 5000, fixed helmet/CORS for Replit proxy
