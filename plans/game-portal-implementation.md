# 像素樂園 Game Portal Implementation Plan

## Overview
Complete the game portal homepage and integrate three HTML5 games (Snake, Block/Tetris, Fruit Ninja) into a cohesive gaming platform.

## Current State Analysis

### Files Structure:
- `stitch/code.html` - Beautiful game portal homepage (needs completion)
- `snake.html` - Complete Snake game
- `block.html` - Complete Tetris/Block game  
- `fruit.html` - Complete Fruit Ninja game
- Other files: README.md, PRD.md, test files

### Homepage Assessment:
The homepage at `stitch/code.html` is 90% complete visually with:
- Modern dark theme with neon accents
- Responsive design using Tailwind CSS
- Three game cards (Block, Fruit, Snake) with placeholder buttons
- Navigation header and footer sections
- Missing: Functional links, proper navigation

## Implementation Tasks

### 1. Homepage Completion (`stitch/code.html` → `index.html`)
- **Copy/Rename**: Move `stitch/code.html` to root as `index.html`
- **Game Card Links**: Add `href` attributes to "開始按鈕" buttons:
  - Block game: Link to `block.html` with `target="_blank"`
  - Fruit game: Link to `fruit.html` with `target="_blank"`
  - Snake game: Link to `snake.html` with `target="_blank"`
- **Navigation Links**: Update header navigation:
  - "遊戲大廳" → `#` (anchor to game cards section)
  - "排行榜" → `#` (placeholder)
  - "社區" → `#` (placeholder)
- **Action Buttons**: 
  - "立即登入" → `#` (placeholder for login modal)
  - "立即註冊" → `#` (placeholder for registration)
  - "探索遊戲" → `#game-cards` (anchor to game section)
  - "了解更多" → `#` (placeholder for about section)

### 2. Game Page Enhancements
Add consistent "返回首頁" (Back to Home) buttons to each game:

#### Snake Game (`snake.html`):
- Add a home button in the header section
- Position: Top-right corner or integrated with existing UI
- Style: Match game's aesthetic (blue gradient theme)

#### Block Game (`block.html`):
- Add home button near control buttons
- Position: In game-info panel alongside pause/restart
- Style: Match existing button styling

#### Fruit Game (`fruit.html`):
- Add home button in game panel
- Position: Top-left or integrated with score/life display
- Style: Simple button matching game's clean design

### 3. Navigation Flow
```
index.html (Home Portal)
    ├── block.html (opens in new tab)
    ├── fruit.html (opens in new tab)
    └── snake.html (opens in new tab)
    
Each game has: "返回首頁" → index.html (in same tab)
```

### 4. Testing Requirements
- [ ] All game card buttons work correctly
- [ ] Games open in new tabs as expected
- [ ] Back-to-home buttons function properly
- [ ] Responsive design works on mobile/tablet
- [ ] No broken links or 404 errors
- [ ] Consistent user experience across all pages

## Technical Details

### File Structure After Implementation:
```
d:/test/
├── index.html (main portal, formerly stitch/code.html)
├── block.html (Tetris game)
├── fruit.html (Fruit Ninja game)
├── snake.html (Snake game)
├── stitch/ (original files backup)
│   ├── code.html (backup)
│   └── screen.png
└── plans/ (documentation)
    └── game-portal-implementation.md
```

### CSS/JS Considerations:
- Homepage uses Tailwind CSS via CDN
- Games use inline CSS/JS (no external dependencies)
- No conflicts expected between different style systems
- All games are self-contained HTML files

## Success Criteria
1. Users can navigate from homepage to any game with one click
2. Games open in new tabs (preserving homepage state)
3. Users can return to homepage from any game
4. Visual consistency maintained across all pages
5. No regression in game functionality

## Timeline & Priority
**Priority Order:**
1. Fix game card links on homepage
2. Add back-to-home buttons to games
3. Test complete navigation flow
4. Update documentation

**Files to Modify:**
1. `stitch/code.html` → `index.html` (game card links)
2. `snake.html` (add home button)
3. `block.html` (add home button)
4. `fruit.html` (add home button)

## Notes
- The homepage design is already excellent - minimal changes needed
- Games are fully functional - only navigation enhancements required
- Consider future enhancements: score tracking, user accounts, leaderboards
- Current implementation focuses on core navigation functionality