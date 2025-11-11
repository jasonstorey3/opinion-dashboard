# Technical Specification: Opinion Competitive Intelligence Dashboard Prototype

## 1. Prototype Scope

### Goal
Build a bare-essentials prototype demonstrating **market pricing comparison** across competitor properties that can be demoed today/tomorrow.

### In-Scope
- Side-by-side property comparison view
- Key metrics display: rent prices, occupancy rates, amenities
- Mock data for 5-7 competitor properties
- Clean, professional UI suitable for stakeholder demos
- Basic filtering/sorting (time permitting)

### Out-of-Scope (for this prototype)
- Real API integrations (PMS or scraping)
- MongoDB backend
- User authentication
- Map visualization
- Export functionality
- Predictive analytics

## 2. Architecture

### Tech Stack
- **Frontend**: Vue 3 (CDN-based, no build step for speed)
- **Mapping**: Leaflet.js (CDN-based open-source mapping library)
- **Data**: Mock data inline (JSON objects with geographic coordinates)
- **Styling**: Tailwind CSS (CDN) for rapid UI development
- **Deployment**: Single HTML file (or simple file structure)

### Data Model

```javascript
Property {
  id: string,
  name: string,
  address: string,
  distance: number,        // miles from user's property
  lat: number,             // latitude coordinate
  lng: number,             // longitude coordinate
  rent: {
    studio: number,
    oneBed: number,
    twoBed: number,
    threeBed: number
  },
  occupancy: number,       // percentage (0-100)
  units: number,           // total units
  amenities: string[],     // ["Pool", "Gym", "Parking"]
  moveInSpecials: string,  // e.g., "1 Month Free"
  lastUpdated: string,     // ISO date
  isUserProperty: boolean  // highlight user's own property
}
```

## 3. UI Components

### Main Dashboard
```
+------------------------------------------+
|  Opinion Competitive Intelligence        |
|  [Filter: Distance ▼] [Sort: Rent ▼]    |
|  [Table] [Cards] [Map] ← View Switcher  |
+------------------------------------------+
|                                          |
|  Property Comparison Table               |
|                                          |
|  Property  | Rent (1BR) | Occ% | Units  |
|  ---------|-----------|------|--------|
|  ★ Your Property | $1,450 | 92% | 150 |
|  Competitor A    | $1,495 | 88% | 180 |
|  Competitor B    | $1,425 | 95% | 120 |
|  ...                                    |
|                                          |
+------------------------------------------+
|  OR: Detailed Cards (expandable)         |
|  OR: Interactive Map with Markers        |
+------------------------------------------+
```

### Property Card (Expanded View)
- Property name & address
- Rent breakdown by unit type
- Occupancy gauge/bar
- Amenities chips
- Move-in specials badge
- Last updated timestamp

### Map View
- Interactive Leaflet.js map centered on user's property
- Custom markers for each property:
  - User property: Gold star, gradient background, larger size
  - Competitors: Color-coded borders (green=cheaper, red=expensive, amber=similar)
- Click markers to open detailed popups
- Distance radius circles when filter applied
- Auto-zoom to fit all visible properties
- Real-time updates based on filter changes

## 4. Key Features (Priority Order)

### P0 - Must Have ✅ COMPLETED
1. Display 5-7 properties in comparison table ✅
2. Show rent (1BR), occupancy %, unit count ✅
3. Highlight user's property vs competitors ✅
4. Responsive design (desktop first) ✅

### P1 - Nice to Have ✅ COMPLETED
5. Expandable card view with full details ✅
6. Sort by rent/occupancy ✅
7. Amenities comparison ✅
8. Move-in specials display ✅

### P2 - If Time Permits ✅ COMPLETED
9. Filter by distance radius ✅
10. Visual occupancy indicators (color-coded) ✅
11. Price difference calculations vs user property ✅

### BONUS - Added Beyond Spec ✅
12. Interactive map view with Leaflet.js ✅
13. Color-coded property markers ✅
14. Distance radius visualization on map ✅
15. Rich property popups with full details ✅
16. Triple view mode switcher (Table/Cards/Map) ✅

## 5. Mock Data Specification

### Sample Properties
1. **Sunset Vista Apartments** (User's Property)
   - 1BR: $1,450 | Occupancy: 92% | 150 units
   - Amenities: Pool, Gym, Pet Friendly

2. **Harbor Pointe Residences** (Competitor)
   - 1BR: $1,495 | Occupancy: 88% | 180 units
   - Amenities: Pool, Gym, Parking, Pet Friendly
   - Special: "2 Weeks Free"

3. **Oakwood Commons** (Competitor)
   - 1BR: $1,425 | Occupancy: 95% | 120 units
   - Amenities: Gym, Parking

*[+4 more competitor properties with varying metrics]*

## 6. Design Principles

### Visual Hierarchy
- User's property prominently marked (★ icon, highlight color)
- Competitive advantages in green (lower rent, higher occupancy)
- Competitive disadvantages in amber/red

### Color Scheme
- Primary: Opinion brand colors (if known, else professional blue/purple)
- Success: Green (#10b981)
- Warning: Amber (#f59e0b)
- Neutral: Gray scale

### Typography
- Headers: Bold, 20-24px
- Body: Regular, 14-16px
- Data values: Monospace for alignment

## 7. Development Approach

### Phase 1 (2 hours)
- Set up Vue 3 app structure
- Create mock data
- Build basic table view

### Phase 2 (1-2 hours)
- Style with Tailwind CSS
- Add property highlight logic
- Implement expandable cards

### Phase 3 (30min - 1 hour)
- Polish UX (transitions, spacing)
- Add filtering/sorting if time allows
- Test on different screen sizes

## 8. Success Criteria

### For Demo
✅ Stakeholders can see 5-7 properties compared side-by-side
✅ User's property is clearly distinguished from competitors
✅ Key pricing and occupancy insights are immediately visible
✅ UI looks professional and production-ready
✅ Demonstrates clear value proposition of the product

### Technical
✅ No console errors
✅ Responsive on desktop (1280px+)
✅ Loads in <1 second
✅ Works in Chrome, Firefox, Safari

## 9. Future Considerations

*Not for this prototype, but documented for next phase:*
- MongoDB backend for data persistence
- Vue CLI build process for production
- Real API integration architecture
- Authentication & multi-tenancy
- Advanced analytics components

## 10. File Structure

```
opinion-dashboard/
├── index.html           # Main app (Vue + Tailwind via CDN)
├── TECHNICAL_SPEC.md    # This file
└── README.md            # Setup instructions
```

---

**Estimated Build Time**: 3-5 hours
**Target Demo Date**: Tomorrow
**Built with**: Vue 3 + Tailwind CSS (CDN)
