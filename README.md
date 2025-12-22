# DiscTrack

A disc golf tracking application for Android, created as a course project for Mobile Programming (Mobiiliohjelmointi) 2024. Track your rounds, find courses in Finland, and analyze your performance statistics.

## Screenshots

<table align="center">
  <tr>
    <td><img src="images/home_screen.png" width="200"/></td>
    <td><img src="images/round_setup.png" width="200"/></td>
    <td><img src="images/round_tracking.png" width="200"/></td>
    <td><img src="images/round_results.png" width="200"/></td>
  </tr>
  <tr>
    <td align="center"><b>Home Screen</b></td>
    <td align="center"><b>Round Setup</b></td>
    <td align="center"><b>Round Tracking</b></td>
    <td align="center"><b>Round Results</b></td>
  </tr>
</table>

<table align="center">
  <tr>
    <td><img src="images/map_view.png" width="200"/></td>
    <td><img src="images/map_view_cluster.png" width="200"/></td>
    <td><img src="images/statistics.png" width="200"/></td>
  </tr>
  <tr>
    <td align="center"><b>Map View</b></td>
    <td align="center"><b>Map with Clustering</b></td>
    <td align="center"><b>Statistics & Analytics</b></td>
  </tr>
</table>

## Features

### Round Tracking
- Log scores for each hole during your round with player rating calculation
- Handle courses with incomplete API data through manual basket/par configuration
- Create custom courses with your own name, basket count, and par values

### Course Discovery
- Switch between map and list views
- Find courses within 25km of your location
- Search and filter courses by name
- Interactive map with custom dark theme, marker clustering, and device compass
- Quick access to recently played courses

### Statistics & Analytics
- View total rounds, courses, holes, throws, and most played course
- Horizontal bar chart showing par performance (birdies, pars, bogeys, etc.)
- Filter statistics by last 10/20 rounds, by year, or all time

## Tech Stack

**Architecture**: MVVM, Repository Pattern, Dependency Injection (Hilt)

**UI**: Jetpack Compose, Material Design 3, Navigation Compose, YCharts

**Data**: Room Database, Retrofit, Kotlin Serialization, DataStore

**Android**: WorkManager, FusedLocationProviderClient, Sensors (Accelerometer/Magnetometer)

**Maps**: Google Maps SDK with android-maps-compose, marker clustering

## Key Learnings & Challenges

### API Data Problem
The original PDGA disc golf course API is no longer available to new developers, so I used the **Disc Golf Metrix API** instead. However, this API has incomplete data - many courses are missing basket counts, par values, or hole information entirely.

**Solution**: Built flexibility into the app with manual data input options, custom course creation, and graceful handling of missing data.

### Technical Skills Developed
- MVVM architecture with complex Room database relationships (one-to-many)
- Google Maps integration with custom styling and performance optimization through marker clustering
- Sensor integration (accelerometer, magnetometer) for compass functionality
- Background sync with WorkManager (weekly course data updates)
- Building flexible UI that adapts to incomplete/variable API data

## Getting Started

### Prerequisites
- Android Studio Hedgehog or newer
- Android SDK 26+ (Android 8.0)
- Google Maps API key

### Setup

1. Clone the repository
   ```bash
   git clone https://github.com/tommanni/DiscTrack.git
   cd DiscTrack
   ```

2. Configure Google Maps API Key
   - Get an API key from [Google Cloud Console](https://console.cloud.google.com/)
   - Enable Maps SDK for Android
   - Create `app/local.properties` file:
     ```properties
     MAPS_API_KEY=your_api_key_here
     ```

3. Build and run in Android Studio

### Permissions
- **Location**: For finding nearby courses and map features
- **Internet**: For fetching course data from Disc Golf Metrix API

## Project Info

This project was created as a course assignment for **Mobile Programming (Mobiiliohjelmointi) 2024**.

**Scope**: Single-player app designed for use in Finland. All data stored locally (no cloud sync). Course information quality depends on Disc Golf Metrix API completeness.

**Inspiration**: UDisc - popular disc golf tracking app

**Data Source**: Disc Golf Metrix API
