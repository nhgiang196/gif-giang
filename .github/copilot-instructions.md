# Christmas Tree 3D Interactive Gift - Copilot Instructions

## Project Overview
This is a **romantic Christmas surprise web application** built with Three.js and MediaPipe for gesture control. The app creates an interactive 3D Christmas tree with photos that responds to hand gestures captured via webcam.

**Purpose**: A personalized gift to surprise a loved one during Christmas with an immersive, gesture-controlled photo experience.

---

## Technology Stack

### Core Libraries
- **Three.js 0.160.0** - 3D graphics and rendering
- **MediaPipe Hand Landmarker** - Real-time hand gesture detection via webcam
- **Post-processing**: EffectComposer, UnrealBloomPass for visual effects
- **No build tools** - Pure vanilla JS with ES6 modules (CDN imports)

### Key Technologies
```javascript
- THREE.PointsMaterial / MeshStandardMaterial / MeshPhysicalMaterial
- THREE.BufferGeometry for particle systems
- WebGL rendering with tone mapping
- Real-time video processing (getUserMedia API)
- Canvas 2D for custom textures
```

---

## Architecture & State Management

### Core State Machine
```javascript
STATE.mode = 'TREE' | 'SCATTER' | 'HEART' | 'PHOTO_FOCUS' | 'LOVE_MESSAGE' | 'FIREWORKS'
```

**State Transitions**:
- `TREE`: Particles form Christmas tree shape (initial state)
- `SCATTER`: Particles explode into sphere (open hand)
- `HEART`: Love mode with "I LOVE YOU" message (two hands forming heart)
- `PHOTO_FOCUS`: Single photo zoom (pinch gesture)
- `LOVE_MESSAGE`: Special message overlay (hold heart gesture)
- `FIREWORKS`: Celebration effect (peace sign gesture)

### Gesture Mappings
| Gesture | Detection Method | Triggered State | Description |
|---------|-----------------|-----------------|-------------|
| **Fist** | `extensionRatio < 1.5` | TREE | All fingers closed, return to tree |
| **Open Palm** | `extensionRatio > 1.7` | SCATTER | All fingers extended, particles explode |
| **Pinch** | `pinchRatio < 0.35` | PHOTO_FOCUS | Thumb + index close, zoom photo |
| **Heart** | Two hands, index+thumb close | HEART | Romantic mode with message |
| **Peace Sign** | Index + middle extended | FIREWORKS | Celebration effect |

**Key Detection Logic** (adaptive to hand size):
```javascript
const handSize = Math.hypot(middleMCP.x - wrist.x, middleMCP.y - wrist.y);
const extensionRatio = avgTipDist / handSize;  // Relative, not absolute
const pinchRatio = pinchDist / handSize;        // Adaptive to hand distance
```

---

## Particle System Architecture

### Particle Types
1. **Gold Spheres** (40%) - Champagne gold metallic spheres
2. **Green Boxes** (30%) - Deep green decorative boxes  
3. **Red Ornaments** (22%) - Glossy red baubles with clearcoat
4. **Candy Canes** (5%) - Striped tubes with custom texture
5. **Dust** (separate system) - Ambient sparkles for atmosphere
6. **Photos** - User uploaded images with gold frames

### Position Calculation
Each particle has 3 target positions:
```javascript
particle.posTree      // Helical tree formation
particle.posScatter   // Spherical explosion
particle.posHeart     // Heart shape (for HEART mode)
```

**Tree Formation**: Helical spiral with density increasing toward base
```javascript
const y = (t * height) - halfHeight;
const angle = t * 50 * Math.PI;  // Multiple rotations
const r = maxRadius * (1.0 - t); // Cone shape
```

**Heart Formation**: Parametric heart equation with soft fill
```javascript
x = 16 * sin³(t)
y = 13cos(t) - 5cos(2t) - 2cos(3t) - cos(4t)
// Then apply radial fill for volume
```

---

## Photo Management System

### Photo Sources (Priority Order)
1. **User upload** via file input (unlimited)
2. **Folder upload** via webkitdirectory (batch upload)
3. **Auto-scan** from `./images/` directory (1.jpg - 200.jpg)
4. **Predefined URLs** (fallback Unsplash images)

### Photo Integration
```javascript
// Photos are added as Particle objects with type='PHOTO'
// Positioned along tree helix with larger spacing
// In SCATTER mode: orbit around center
// In PHOTO_FOCUS mode: selected photo zooms to center
```

**Frame Design**: Gold metallic border with aspect-ratio preservation

---

## Visual Effects System

### Post-Processing Pipeline
```javascript
EffectComposer
├── RenderPass (main scene)
└── UnrealBloomPass (glow effects)
    ├── threshold: 0.7
    ├── strength: 0.45
    └── radius: 0.4
```

### Lighting Setup
- **Ambient**: 0.6 intensity for base illumination
- **Point Light**: Orange glow from tree center
- **Spot Light (Gold)**: 1200 intensity from top-right
- **Spot Light (Blue)**: 600 intensity for contrast
- **Environment**: RoomEnvironment for realistic reflections

### Material Properties
- **Metalness**: 0.2-1.0 (gold = 1.0, green = 0.2)
- **Roughness**: 0.1-0.8 (smooth to matte)
- **Emissive**: Subtle glow for depth
- **Tone Mapping**: ReinhardToneMapping @ 2.2 exposure

---

## Code Conventions & Style

### Naming Conventions
```javascript
// Constants: UPPER_SNAKE_CASE
const CONFIG = { ... };
const STATE = { ... };

// Classes: PascalCase
class Particle { ... }

// Functions: camelCase
function createParticles() { ... }
function updatePhotoLayout() { ... }

// Three.js objects: descriptive names
const mainGroup, photoMeshGroup, particleSystem
```

### File Organization
```
project/
├── images/               # User photos (auto-scanned)
│   ├── (1).jpg - (200).jpg
├── audio/
│   ├── music.mp3        # Background music
│   └── voice.mp3        # Secret message (optional)
├── .github/
│   └── copilot-instructions.md
└── christmas_tree_enhanced.html  # Main file
```

### Performance Best Practices
- **Particle count limits**: ~2000 main + 2500 dust = 4500 total
- **Texture size**: 128x128 for procedural textures
- **Video resolution**: 640x480 max for webcam
- **PixelRatio**: Capped at 2 for performance
- **Geometry reuse**: Single geometry shared by material instances

---

## Features to Implement (Roadmap)

### Phase 1: Essential Romantic Features ✅
- [x] Background music player with loop
- [x] Heart gesture mode (two-hand detection)
- [x] "I LOVE YOU" animated text overlay
- [ ] Photo captions with dates/locations
- [ ] Music play/pause button

### Phase 2: Visual Polish 🎨
- [ ] Falling snow particles (continuous)
- [ ] Fireworks particle explosion effect
- [ ] Glowing trail following hand movement
- [ ] Sparkle particles orbiting photos
- [ ] Aurora background gradient animation

### Phase 3: Advanced Interactive 🚀
- [ ] Peace sign gesture → fireworks trigger
- [ ] Swipe gestures for photo navigation
- [ ] Hand height controls music volume
- [ ] Secret message sequence (specific gesture combo)
- [ ] Voice message trigger on special photo
- [ ] Countdown timer to midnight/special time

### Phase 4: Personalization 💕
- [ ] Custom message input field
- [ ] "Made with ❤️ for [Name]" watermark
- [ ] Photo captions overlay
- [ ] Timeline view of memories
- [ ] Gift box opening animation
- [ ] Proposal mode (optional easter egg)

---

## Common Development Tasks

### Adding New Particle Type
```javascript
// 1. Create geometry & material
const newGeo = new THREE.SphereGeometry(0.5, 16, 16);
const newMat = new THREE.MeshStandardMaterial({
    color: 0xFFFFFF,
    metalness: 0.5,
    roughness: 0.3
});

// 2. Add to particle creation loop
if (rand < 0.XX) {
    mesh = new THREE.Mesh(newGeo, newMat);
    type = 'NEW_TYPE';
}

// 3. Update Particle.update() for custom behavior
```

### Adding New Gesture
```javascript
// 1. Define detection logic in processGestures()
const newGestureDist = Math.hypot(lm[X].x - lm[Y].x, ...);
const newGestureRatio = newGestureDist / handSize;

if (newGestureRatio < THRESHOLD) {
    STATE.mode = 'NEW_MODE';
}

// 2. Add state handling in animate()
if (STATE.mode === 'NEW_MODE') {
    // Custom animation logic
}
```

### Adding New Visual Effect
```javascript
// 1. Create effect in setupPostProcessing()
import { NewEffectPass } from 'three/addons/...';
const newEffect = new NewEffectPass(...);
composer.addPass(newEffect);

// 2. Update in animate loop
newEffect.uniforms.time.value = clock.elapsedTime;
```

### Optimizing Performance
```javascript
// Check current performance
console.log(renderer.info.render); // Draw calls, triangles

// Reduce if needed:
- Lower particle counts in CONFIG
- Reduce video resolution
- Disable bloom temporarily
- Use simpler geometries (reduce segments)
```

---

## Debugging Tips

### Common Issues & Solutions

**Gesture not triggering**:
- Check `debugInfo.innerText` display
- Verify `handSize > 0.02` (hand too far from camera)
- Adjust ratio thresholds (different hand sizes)
- Ensure good lighting on hand

**Photos not loading**:
- Check browser console for CORS errors
- Verify file paths (case-sensitive on some servers)
- Test with predefined URLs first
- Check file input `accept="image/*"`

**Performance issues**:
- Reduce `CONFIG.particles.count`
- Lower `renderer.setPixelRatio(1)`
- Disable bloom: `composer.removePass(bloomPass)`
- Use `stats.js` to monitor FPS

**Webcam not starting**:
- Check HTTPS (required for getUserMedia)
- Grant camera permissions
- Test on localhost or deployed HTTPS site
- Check MediaPipe WASM loading

### Debug Mode
Press `H` key to toggle UI visibility for cleaner screenshots.

---

## Romantic Customization Guide

### Personal Touches to Add
1. **Replace default photos**: Add your couple photos in `./images/`
2. **Custom music**: Replace `./audio/music.mp3` with her favorite song
3. **Love message**: Edit `"I LOVE YOU ❤️"` text to your message
4. **Color theme**: Adjust `CONFIG.colors` for her favorite colors
5. **Title**: Change `"Merry Christmas"` to personalized greeting

### Easter Egg Ideas
- Secret photo revealed on specific date/time
- Voice message on anniversary photo
- Proposal message on pinch gesture (if applicable 💍)
- Hidden letter appearing after 5 heart gestures
- Confetti burst on special word spoken (Web Speech API)

---

## Browser Compatibility
- **Chrome/Edge**: ✅ Full support
- **Firefox**: ✅ Good (may need WebGL tweaks)
- **Safari**: ⚠️ Limited (MediaPipe may have issues)
- **Mobile**: ⚠️ Performance limited, front camera only

**Recommended**: Latest Chrome on desktop with good webcam lighting.

---

## Deployment Checklist
- [ ] Test all gestures with target user's hand size
- [ ] Optimize photos (compress to <500KB each)
- [ ] Test on target device/browser
- [ ] Add personal photos (remove placeholder images)
- [ ] Customize colors/text for recipient
- [ ] Deploy to HTTPS (required for webcam)
- [ ] Test audio autoplay (may need user interaction)
- [ ] Clear browser cache before showing
- [ ] Prepare backup plan if webcam fails (mouse controls?)

## User's suggest structure

project/
├── .github/copilot-instructions.md      ✅ Keep
├── versions/                            🎄 Main versions
│   ├── simple/index.html
│   ├── luxury/index.html
│   └── enhanced/index.html
├── assets/                              🎨 Shared resources
│   ├── images/
│   └── audio/
├── archive/                             📦 Old files
├── index.html                           (Landing page)
└── README.md
---

Or even use new structed suggested by AI:

gesture-Christmas_tree-3d_with_photo/
│
├── .github/
│   └── copilot-instructions.md         ✅ Keep (already good)
│
├── docs/                                📚 NEW - Documentation
│   ├── README.md                        (Move from root)
│   ├── CHANGELOG.md                     (Track version history)
│   └── DEVELOPMENT.md                   (Setup & contribution guide)
│
├── assets/                              🎨 NEW - Shared resources
│   ├── images/                          (Photos for all versions)
│   │   ├── demo/                        (Demo photos)
│   │   └── user/                        (User uploaded - gitignore)
│   ├── audio/                           
│   │   ├── music.mp3
│   │   └── voice.mp3
│   └── textures/                        (Custom textures if needed)
│
├── src/                                 💎 NEW - Source code (modular)
│   ├── core/                            (Reusable modules)
│   │   ├── three-setup.js               (Scene, camera, renderer)
│   │   ├── particle-system.js           (Particle class & logic)
│   │   ├── gesture-detector.js          (MediaPipe wrapper)
│   │   ├── photo-manager.js             (Photo loading & layout)
│   │   └── audio-controller.js          (Music control)
│   │
│   ├── effects/                         (Visual effects)
│   │   ├── snow.js
│   │   ├── fireworks.js
│   │   └── bloom.js
│   │
│   ├── styles/                          (CSS modules)
│   │   ├── main.css
│   │   ├── ui.css
│   │   └── animations.css
│   │
│   └── utils/                           (Helper functions)
│       ├── texture-generator.js
│       └── math-helpers.js
│
├── versions/                            🎄 NEW - Different surprise pages
│   ├── v1-simple/                       (From Another/index ver1.1)
│   │   ├── index.html
│   │   └── README.md
│   │
│   ├── v2-luxury/                       (From chistmas_tree_final)
│   │   ├── index.html
│   │   └── README.md
│   │
│   ├── v3-enhanced/                     (christmas_tree_enhanced)
│   │   ├── index.html
│   │   └── README.md
│   │
│   └── v4-future/                       🚀 (Your next creative version)
│       ├── index.html
│       └── README.md
│
├── public/                              🌐 NEW - Deployable builds
│   ├── index.html                       (Landing page with version selector)
│   ├── v1/                              (Built version 1)
│   ├── v2/                              (Built version 2)
│   └── v3/                              (Built version 3)
│
├── archive/                             📦 NEW - Old development files
│   └── prototypes/                      (All other HTML files)
│       ├── christmas_tree.html
│       ├── christmas_tree2.html
│       ├── christmas_tree3.html
│       └── ... (other experiments)
│
├── scripts/                             🛠️ NEW - Build & utility scripts
│   ├── build.js                         (Bundle versions)
│   ├── deploy.sh                        (Deploy to GitHub Pages)
│   └── optimize-images.js               (Compress photos)
│
├── .gitignore                           ✅ Update (ignore user uploads)
├── package.json                         🆕 NEW - For dependencies
├── LICENSE                              ✅ Keep
└── README.md                            📝 NEW - Project overview


## License & Credits
- **Three.js**: MIT License
- **MediaPipe**: Apache 2.0
- **Created by**: vandiep (© by vandiep)
- **Purpose**: Personal romantic gift

---

**Remember**: This is a gift from the heart. Focus on the emotions and memories, not just the code. The imperfections make it more personal. ❤️

*Last Updated: December 23, 2025*
