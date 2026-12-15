# Where2Meet Client-Side Architecture (Finding Locations Focus)

## 1. Executive Summary

This document outlines the architecture for a complete rewrite of the **Where2Meet** client, focusing exclusively on its core value proposition: **Finding the optimal meeting point for a group**.

The new application will be a streamlined, single-purpose tool. It will not include complex user authentication, social profiles, or curated lists. It is designed to be a "utility" that users can open, use immediately, and share.

## 2. Core Feature Scope

The application will focus on a single linear workflow:
1.  **Input**: Users add multiple starting locations (participants).
2.  **Process**: The system calculates the geometric center (Centroid) or Minimum Enclosing Circle (MEC).
3.  **Search**: Users search for venues (POIs) near that center.
4.  **Result**: Users view and select the best meeting spot.

## 3. Tech Stack & Tools

-   **Framework**: Next.js 15 (App Router)
-   **Language**: TypeScript
-   **Styling**: Tailwind CSS (with `tailwind-merge` and `clsx`)
-   **State Management**: Zustand (Global interactive state)
-   **Maps**: `@vis.gl/react-google-maps` (Official Google Maps React components)
-   **API Client**: TanStack Query (React Query) for server state (Places search)
-   **Icons**: Lucide React

## 4. Project Structure

The structure is flattened to reflect the single-feature nature of the app.

```
src/
├── app/
│   ├── page.tsx                # Main Application View (Split Screen)
│   ├── layout.tsx              # Global Providers (Map, Query, Toast)
│   └── api/                    # Next.js API Routes (Proxy for Google APIs)
│       ├── places/             # Proxy for Places API
│       └── geocode/            # Proxy for Geocoding
├── components/
│   ├── map/
│   │   ├── MapContainer.tsx    # Wrapper for Google Map
│   │   ├── Markers.tsx         # Participant & Candidate Markers
│   │   └── MapControls.tsx     # Zoom, Recenter controls
│   ├── sidebar/
│   │   ├── LocationInput.tsx   # Autocomplete Input for Participants
│   │   ├── ParticipantList.tsx # List of added locations
│   │   └── VenueList.tsx       # Search results
│   └── ui/                     # Atomic UI (Button, Card, Input)
├── lib/
│   ├── algorithms.ts           # Client-side Centroid/MEC logic
│   ├── google-maps.ts          # Google Maps helpers
│   └── utils.ts                # General helpers
├── store/
│   └── useMeetingStore.ts      # Global State (Participants, Results)
└── types/
    └── index.ts                # Shared Types
```

## 5. Data Flow & State Management

We will use **Zustand** for the application state because the interaction is highly client-side and synchronous (adding a point immediately updates the map).

### `useMeetingStore`
```typescript
interface Participant {
  id: string;
  name: string; // Optional (e.g., "Friend 1")
  lat: number;
  lng: number;
  address: string;
}

interface MeetingState {
  // State
  participants: Participant[];
  centroid: { lat: number; lng: number } | null;
  searchRadius: number;
  selectedCategory: string;
  candidates: PlaceResult[];
  
  // Actions
  addParticipant: (location: PlaceResult) => void;
  removeParticipant: (id: string) => void;
  updateCentroid: () => void; // Recalculates center when participants change
  setCandidates: (places: PlaceResult[]) => void;
}
```

### API Interactions (React Query)
We will use React Query for async operations that hit external APIs.
-   `usePlaceSearch(query, location, radius)`: Fetches venues.
-   `useGeocode(address)`: Converts text to coordinates (if not using Autocomplete).

## 6. Detailed Workflow

### Step 1: Landing & Input
-   **UI**: A large map on the right (or top on mobile), a sidebar on the left (or bottom).
-   **Action**: User types an address into `LocationInput`.
-   **Logic**: 
    -   Google Places Autocomplete suggests locations.
    -   User selects a location.
    -   `addParticipant` action is fired.
    -   Map pans to show the new participant.

### Step 2: Aggregation
-   **Trigger**: As soon as 2+ participants are added.
-   **Logic**:
    -   `updateCentroid` is triggered automatically.
    -   **Algorithm**: Calculate the average Lat/Lng (Centroid) of all participants.
    -   **Visual**: A special "Meeting Center" marker appears on the map. The map fits bounds to include all participants and the center.

### Step 3: Venue Discovery
-   **UI**: "Search Nearby" buttons appear (e.g., "Coffee", "Restaurants", "Bars").
-   **Action**: User clicks "Coffee".
-   **Logic**:
    -   `usePlaceSearch` query fires with `location=centroid` and `radius=calculated_radius`.
    -   Results are displayed in `VenueList` and as markers on the map.

### Step 4: Selection
-   **UI**: User clicks a venue in the list or on the map.
-   **Action**: 
    -   Map highlights the selected venue.
    -   Sidebar shows details (Rating, Photos, Open Status).
    -   "Open in Maps" button allows navigation.

## 7. Algorithms (Client-Side)

Since we are removing the complex backend for this version, we can perform geometric calculations client-side for instant feedback.

**Centroid Calculation**:
```typescript
function calculateCentroid(points: {lat: number, lng: number}[]) {
  if (points.length === 0) return null;
  const totalLat = points.reduce((sum, p) => sum + p.lat, 0);
  const totalLng = points.reduce((sum, p) => sum + p.lng, 0);
  return { lat: totalLat / points.length, lng: totalLng / points.length };
}
```

## 8. Future Extensibility
While this rewrite focuses on the core utility, the structure allows for future expansion:
-   **Shareable Links**: We can encode the participant coordinates into the URL (e.g., `?p1=lat,lng&p2=lat,lng`) to allow sharing the state without a database.
-   **Backend**: If we need to persist sessions later, we can add a simple database and sync the `useMeetingStore` state.

