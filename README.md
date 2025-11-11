# Opinion Competitive Intelligence Dashboard - Prototype

A demo-ready prototype showcasing market pricing comparison for multi-family property management.

## Quick Start

### View the Dashboard

Simply open the dashboard in your browser:

```bash
open dashboard.html
```

Or drag `dashboard.html` into any web browser (Chrome, Firefox, Safari, Edge).

**That's it!** No installation, no build process, no dependencies to install.

## What's Included

### Features Demonstrated

✅ **Property Comparison Table**
- Side-by-side comparison of 7 properties (1 user property + 6 competitors)
- Key metrics: rent prices, occupancy rates, unit counts
- Your property is highlighted with a ★ star

✅ **Market Intelligence Summary**
- Average market rent calculation
- Your rent vs. market differential
- Average occupancy across competitors
- Properties tracked counter

✅ **Triple View Modes**
- **Table View**: Compact, scannable data table
- **Card View**: Rich property cards with full details
- **Map View**: Geographic visualization with interactive markers

✅ **Filtering & Sorting**
- Filter by distance radius (1, 3, 5 miles)
- Sort by distance, rent, occupancy, or units
- Real-time updates

✅ **Visual Indicators**
- Color-coded pricing (green = lower, red = higher than your property)
- Occupancy progress bars with color thresholds
- Move-in specials badges
- Amenities chips

✅ **Interactive Map Features**
- Geographic property markers with color-coded borders
- Your property marked with gold star
- Click markers to view detailed property popups
- Distance radius circles (when filter is active)
- Auto-zoom to fit all visible properties
- Real-time updates when filters change

✅ **Responsive Design**
- Works on desktop, tablet, and mobile
- Professional gradient header
- Smooth transitions and hover effects

## Demo Script

Use this script when presenting to stakeholders:

### 1. Opening View (30 seconds)
"This is Opinion's Competitive Intelligence Dashboard. At a glance, you can see how your property — Sunset Vista Apartments — compares to 6 competitors in the area."

### 2. Summary Metrics (30 seconds)
"The top cards show key market insights:
- Average market rent is $1,482 for a 1-bedroom
- Our property is $32 below market, giving us a competitive pricing advantage
- Market-wide occupancy is 89%, and we're outperforming at 92%"

### 3. Table View (45 seconds)
"In table view, you can quickly scan all properties. Notice:
- Our property is highlighted at the top
- Competitor pricing is color-coded: green means they're cheaper, red means more expensive
- You can see occupancy bars at a glance
- Move-in specials are flagged immediately"

### 4. Filtering (30 seconds)
"You can filter by distance — let's see only properties within 1 mile. Now we're comparing against our immediate competitors."

### 5. Sorting (20 seconds)
"Sort by rent to see who's cheapest to most expensive. Or by occupancy to see who's struggling with vacancy."

### 6. Card View (45 seconds)
"Switch to card view for detailed property profiles. Each card shows:
- Full rent breakdown (studio, 1BR, 2BR, 3BR)
- Occupancy percentage with visual bar
- Complete amenities list
- Data freshness indicator

This is perfect when you want to deep-dive on specific competitors."

### 7. Map View (60 seconds)
"Now let's look at the map view - this is where competitive intelligence really comes to life.

You can see all properties geographically. Our property is marked with a gold star. Notice how competitor markers are color-coded:
- Green border means their rent is lower
- Red border means higher
- Amber means similar pricing

When I apply a distance filter - say 3 miles - watch how the map draws a radius circle and only shows properties within that range. This is perfect for understanding your immediate competitive landscape.

Click any marker to see detailed property information in a popup: rent, occupancy, amenities, and special offers."

### 8. Closing (30 seconds)
"This is just the MVP. Next phases will add:
- Real-time data from PMS integrations and web scraping
- Predictive pricing analytics
- Integration with Opinion's resident satisfaction data
- Automated alerts when competitors change pricing

This gives Opinion clients a massive competitive advantage without expensive enterprise tools."

**Total Demo Time**: ~5 minutes

## Technical Details

### Tech Stack
- **Frontend**: Vue 3 (CDN)
- **Styling**: Tailwind CSS (CDN)
- **Mapping**: Leaflet.js (CDN)
- **Data**: Mock JSON (inline)
- **Map Tiles**: OpenStreetMap

### Browser Requirements
- Any modern browser (Chrome 90+, Firefox 88+, Safari 14+, Edge 90+)
- JavaScript enabled
- No internet connection required (after initial load)

## Mock Data Overview

The prototype includes 7 properties:

1. **Sunset Vista Apartments** (Your Property)
   - 1BR: $1,450 | 92% occupancy | 150 units
   - Located at: 123 Ocean Blvd, San Diego, CA

2. **Harbor Pointe Residences** (Competitor)
   - 1BR: $1,495 | 88% occupancy | 180 units
   - Special: "2 Weeks Free"

3. **Oakwood Commons** (Competitor)
   - 1BR: $1,425 | 95% occupancy | 120 units

4. **Riverside Gardens** (Competitor)
   - 1BR: $1,550 | 85% occupancy | 200 units
   - Special: "$500 Off"

5. **Mountain View Terrace** (Competitor)
   - 1BR: $1,395 | 90% occupancy | 95 units

6. **Bayshore Luxury Living** (Competitor)
   - 1BR: $1,650 | 82% occupancy | 220 units
   - Special: "1 Month Free"

7. **Cedar Park Apartments** (Competitor)
   - 1BR: $1,350 | 93% occupancy | 140 units

## Customization

### Changing Mock Data

Edit `dashboard.html` and modify the `properties` array in the `data()` function (around line 360).

### Adjusting Colors

The dashboard uses Opinion's brand gradient (purple/indigo). To customize:
- Header gradient: Line 65 (`bg-gradient-to-r from-indigo-600 to-purple-600`)
- User property card: Line 30 (`.user-property` gradient)

### Adding Your Logo

Add an `<img>` tag in the header section (around line 144).

## Next Steps

### Phase 2 Features
- [ ] Connect to real PMS APIs (Yardi, Entrata, RealPage)
- [ ] Implement web scraping for Apartments.com, Zillow
- [ ] Add map-based visualization
- [ ] Export reports to PDF/Excel
- [ ] User authentication & multi-tenancy

### Production Deployment
- Set up Vue CLI project with proper build process
- Implement MongoDB backend for data persistence
- Add backend API layer (Node.js/Express or Python/FastAPI)
- Deploy to Vercel/AWS/Azure

## Questions?

- **Technical Spec**: See `TECHNICAL_SPEC.md` for architecture details
- **Product Brief**: See original brief for full feature roadmap

---

Built with ❤️ for Opinion
