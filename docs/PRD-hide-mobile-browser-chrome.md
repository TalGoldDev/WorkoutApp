# PRD: Hide Mobile Browser Chrome for Native App Experience

## Overview

This document outlines the requirements for implementing a native app-like experience on mobile devices by hiding the browser's address bar, search bar, and navigation controls (collectively known as "browser chrome").

---

## Problem Statement

When users access a web application through a mobile browser, the browser chrome (address bar, search bar, navigation buttons) consumes valuable screen real estate and creates a less immersive experience compared to native mobile apps. This leads to:

- Reduced viewport height for app content
- Visual distinction from native apps that may reduce user trust
- Accidental navigation away from the app
- Inconsistent experience across browsing sessions

---

## Goals

| Goal | Description |
|------|-------------|
| **Immersive Experience** | Provide a fullscreen, native app-like experience on mobile devices |
| **Increased Engagement** | Reduce accidental exits and improve session duration |
| **Brand Consistency** | Present the app with custom branding (splash screen, icons, theme colors) |
| **Offline Capability** | Enable basic functionality without network connectivity |

---

## Target Platforms

| Platform | Mechanism |
|----------|-----------|
| iOS Safari | Add to Home Screen + PWA manifest |
| Android Chrome | Add to Home Screen + PWA manifest |
| Android Samsung Internet | Add to Home Screen + PWA manifest |
| Android Firefox | Add to Home Screen + PWA manifest |

---

## Functional Requirements

### FR-1: PWA Manifest Configuration

**Priority:** P0 (Critical)

Create a `manifest.json` file with the following required properties:

```json
{
  "name": "Your App Full Name",
  "short_name": "AppName",
  "description": "Brief description of your application",
  "start_url": "/",
  "display": "standalone",
  "orientation": "portrait",
  "background_color": "#ffffff",
  "theme_color": "#2563eb",
  "icons": [
    {
      "src": "/icons/icon-192.png",
      "sizes": "192x192",
      "type": "image/png",
      "purpose": "any maskable"
    },
    {
      "src": "/icons/icon-512.png",
      "sizes": "512x512",
      "type": "image/png",
      "purpose": "any maskable"
    }
  ]
}
```

**Display Mode Options:**
| Mode | Browser Chrome | Use Case |
|------|---------------|----------|
| `fullscreen` | None (no status bar) | Games, immersive media |
| `standalone` | Status bar only | Most apps (recommended) |
| `minimal-ui` | Minimal navigation | Content-heavy apps |
| `browser` | Full browser UI | Default fallback |

---

### FR-2: HTML Meta Tags

**Priority:** P0 (Critical)

Add the following meta tags to the `<head>` of your HTML:

```html
<!-- PWA Manifest Link -->
<link rel="manifest" href="/manifest.json" />

<!-- Theme Color (matches browser UI on Android) -->
<meta name="theme-color" content="#2563eb" />

<!-- iOS Specific Tags -->
<meta name="apple-mobile-web-app-capable" content="yes" />
<meta name="apple-mobile-web-app-status-bar-style" content="default" />
<meta name="apple-mobile-web-app-title" content="App Name" />
<link rel="apple-touch-icon" href="/icons/icon-192.png" />

<!-- Viewport Configuration -->
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover" />
```

**Status Bar Style Options (iOS):**
| Value | Appearance |
|-------|------------|
| `default` | White background, black text |
| `black` | Black background, white text |
| `black-translucent` | Transparent, content extends behind |

---

### FR-3: Service Worker Registration

**Priority:** P1 (High)

Implement a service worker for offline caching and PWA installability:

```javascript
// In main JavaScript file
if ('serviceWorker' in navigator) {
  window.addEventListener('load', () => {
    navigator.serviceWorker.register('/service-worker.js')
      .then(registration => {
        console.log('SW registered:', registration.scope);
      })
      .catch(error => {
        console.error('SW registration failed:', error);
      });
  });
}
```

**Basic Service Worker (`service-worker.js`):**

```javascript
const CACHE_NAME = 'app-cache-v1';
const STATIC_ASSETS = [
  '/',
  '/index.html',
  '/styles.css',
  '/app.js',
  '/icons/icon-192.png',
  '/icons/icon-512.png'
];

// Install event - cache static assets
self.addEventListener('install', event => {
  event.waitUntil(
    caches.open(CACHE_NAME)
      .then(cache => cache.addAll(STATIC_ASSETS))
  );
});

// Fetch event - serve from cache, fallback to network
self.addEventListener('fetch', event => {
  event.respondWith(
    caches.match(event.request)
      .then(response => response || fetch(event.request))
  );
});
```

---

### FR-4: App Icons

**Priority:** P0 (Critical)

Provide icons in the following sizes:

| Size | Purpose |
|------|---------|
| 72x72 | Android legacy |
| 96x96 | Android legacy |
| 128x128 | Chrome Web Store |
| 144x144 | Android |
| 152x152 | iOS |
| 192x192 | Android/Chrome (required) |
| 384x384 | Android |
| 512x512 | Android splash screen (required) |

**Icon Requirements:**
- PNG format with transparency
- Square aspect ratio
- Include `"purpose": "maskable"` for adaptive icons on Android

---

### FR-5: iOS Splash Screens (Optional)

**Priority:** P2 (Medium)

Add splash screen images for iOS devices:

```html
<!-- iPhone X / XS / 11 Pro -->
<link rel="apple-touch-startup-image"
      href="/splash/splash-1125x2436.png"
      media="(device-width: 375px) and (device-height: 812px) and (-webkit-device-pixel-ratio: 3)">

<!-- iPhone XR / 11 -->
<link rel="apple-touch-startup-image"
      href="/splash/splash-828x1792.png"
      media="(device-width: 414px) and (device-height: 896px) and (-webkit-device-pixel-ratio: 2)">

<!-- Add more sizes as needed -->
```

---

### FR-6: Safe Area Handling

**Priority:** P1 (High)

Handle notches and rounded corners on modern devices:

```css
/* Use CSS environment variables for safe areas */
.app-container {
  padding-top: env(safe-area-inset-top);
  padding-bottom: env(safe-area-inset-bottom);
  padding-left: env(safe-area-inset-left);
  padding-right: env(safe-area-inset-right);
}

/* For fixed headers */
.header {
  padding-top: calc(16px + env(safe-area-inset-top));
}

/* For fixed footers */
.footer {
  padding-bottom: calc(16px + env(safe-area-inset-bottom));
}
```

Requires `viewport-fit=cover` in the viewport meta tag.

---

## Technical Requirements

### TR-1: HTTPS Requirement

**Priority:** P0 (Critical)

The application MUST be served over HTTPS. Service workers and PWA features require a secure context.

**Exceptions:**
- `localhost` for development

---

### TR-2: Standalone Mode Detection

**Priority:** P2 (Medium)

Detect when the app is running in standalone mode:

```javascript
// Check if running as installed PWA
const isStandalone = () => {
  return (
    window.matchMedia('(display-mode: standalone)').matches ||
    window.navigator.standalone === true || // iOS Safari
    document.referrer.includes('android-app://') // Android TWA
  );
};

// Listen for display mode changes
window.matchMedia('(display-mode: standalone)')
  .addEventListener('change', (e) => {
    if (e.matches) {
      console.log('App is now in standalone mode');
    }
  });
```

---

### TR-3: Install Prompt Handling

**Priority:** P1 (High)

Capture and customize the install prompt:

```javascript
let deferredPrompt;

window.addEventListener('beforeinstallprompt', (e) => {
  // Prevent automatic prompt
  e.preventDefault();
  // Store event for later use
  deferredPrompt = e;
  // Show custom install button
  showInstallButton();
});

function installApp() {
  if (deferredPrompt) {
    deferredPrompt.prompt();
    deferredPrompt.userChoice.then((result) => {
      if (result.outcome === 'accepted') {
        console.log('User installed the app');
      }
      deferredPrompt = null;
    });
  }
}
```

---

### TR-4: Prevent Pull-to-Refresh (Optional)

**Priority:** P3 (Low)

Prevent browser pull-to-refresh gesture if it conflicts with app UX:

```css
/* Prevent overscroll behavior */
html, body {
  overscroll-behavior: none;
}

/* Or just prevent pull-to-refresh */
body {
  overscroll-behavior-y: contain;
}
```

---

## Implementation Checklist

### Phase 1: Core PWA Setup
- [ ] Create `manifest.json` with required properties
- [ ] Add manifest link to HTML `<head>`
- [ ] Add all required meta tags
- [ ] Generate and add app icons (192x192, 512x512 minimum)
- [ ] Implement basic service worker
- [ ] Register service worker in app

### Phase 2: Enhanced Experience
- [ ] Add theme color meta tag
- [ ] Implement iOS-specific meta tags
- [ ] Add maskable icons for Android
- [ ] Handle safe areas with CSS env()
- [ ] Add viewport-fit=cover

### Phase 3: Polish
- [ ] Add iOS splash screens
- [ ] Implement custom install prompt
- [ ] Add standalone mode detection
- [ ] Configure overscroll behavior
- [ ] Test on multiple devices

---

## Testing Requirements

### Device Testing Matrix

| Device | Browser | Test Cases |
|--------|---------|------------|
| iPhone (iOS 15+) | Safari | Add to Home Screen, standalone mode |
| iPhone (iOS 15+) | Chrome | Limited PWA support |
| Android (10+) | Chrome | Install prompt, standalone mode |
| Android (10+) | Samsung Internet | Add to Home Screen |
| Android (10+) | Firefox | Add to Home Screen |

### Test Cases

1. **TC-1:** Verify manifest is accessible at `/manifest.json`
2. **TC-2:** Verify service worker registers successfully
3. **TC-3:** Verify "Add to Home Screen" option appears
4. **TC-4:** Verify app opens in standalone mode after installation
5. **TC-5:** Verify browser chrome is hidden in standalone mode
6. **TC-6:** Verify app works offline (basic functionality)
7. **TC-7:** Verify safe areas are handled on notched devices
8. **TC-8:** Verify theme color appears in browser UI (Android)

### Lighthouse PWA Audit

Run Lighthouse audit and ensure:
- Installable: ✓
- PWA Optimized: Score > 90

---

## Success Metrics

| Metric | Target | Measurement |
|--------|--------|-------------|
| PWA Install Rate | 10% of mobile users | Analytics event on install |
| Standalone Session Rate | 50% of returning mobile users | Display mode detection |
| Session Duration (Standalone) | 2x browser sessions | Analytics comparison |
| Bounce Rate (Standalone) | 50% reduction | Analytics comparison |

---

## Known Limitations

| Limitation | Platform | Workaround |
|------------|----------|------------|
| No install prompt | iOS Safari | Show manual instructions |
| Limited background sync | iOS | Use push notifications |
| No badge API | iOS | N/A |
| Requires user action to install | All | Custom install UI/prompts |
| Browser-opened links exit standalone | All | Use in-app browser or handle links |

---

## References

- [Web App Manifest Spec](https://www.w3.org/TR/appmanifest/)
- [PWA Documentation (web.dev)](https://web.dev/progressive-web-apps/)
- [Safari Web Content Guide](https://developer.apple.com/library/archive/documentation/AppleApplications/Reference/SafariWebContent/)
- [Maskable Icons](https://web.dev/maskable-icon/)

---

## Revision History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2026-01-03 | - | Initial PRD |
