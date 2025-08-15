# TrailConnect - Social Event Management App

## 📱 Project Overview

TrailConnect is a comprehensive Android application designed to help users discover, create, and manage social events. Built with modern Android development practices, the app provides a seamless experience for event organizers and attendees alike.

## ✨ Key Features

### 🔐 Authentication & User Management
- **Google Sign-In Integration**: Seamless authentication using Google accounts
- **Email/Password Authentication**: Traditional login system with Firebase Auth
- **User Profile Management**: Edit profile information and manage personal details
- **Local Storage**: Offline user data persistence for better performance

### 🎉 Event Management
- **Create Events**: Comprehensive event creation with multiple image uploads
- **Event Details**: Rich event information including time, location, and descriptions
- **Image Carousel**: Multiple image support for event galleries
- **Location Services**: Address autocomplete with Geoapify integration
- **Date & Time Picker**: Intuitive scheduling interface

### 🗺️ Location & Mapping
- **Google Maps Integration**: Interactive map views for event locations
- **Address Autocomplete**: Smart location suggestions powered by Geoapify API
- **Geocoding**: Convert addresses to coordinates and vice versa

### 🔍 Discovery & Search
- **Event Discovery**: Browse recent and upcoming events
- **Search Functionality**: Find events by keywords and filters
- **Swipe Refresh**: Pull-to-refresh for updated event listings
- **Event Categories**: Organized event browsing experience

### 👥 Social Features
- **Attendee Management**: Track who's coming to events
- **Avatar System**: Visual representation of attendees
- **Event Sharing**: Share events with friends and social networks

### 🖼️ Media Management
- **Image Upload**: Support for multiple image formats
- **Image Storage**: Firebase Storage integration for reliable media hosting
- **Image Compression**: Optimized image handling for better performance

## 🏗️ Technical Architecture

### **Frontend**
- **Language**: Java
- **Minimum SDK**: API 27 (Android 8.1)
- **Target SDK**: API 36 (Android 14)
- **UI Framework**: Material Design Components
- **Layout System**: ConstraintLayout with RecyclerViews

### **Backend Services**
- **Firebase Authentication**: User management and security
- **Firebase Firestore**: NoSQL database for event and user data
- **Firebase Storage**: Media file storage and management
- **Google Services**: Maps, Location, and Sign-In integration

### **External APIs**
- **Geoapify**: Location services and address autocomplete
- **ImgBB**: Image hosting and management
- **Google Maps**: Location visualization and geocoding


## 🚀 Getting Started

### Prerequisites
- Android Studio Arctic Fox or later
- Android SDK API 27+
- Google Services account
- Firebase project setup
- Geoapify API key
- ImgBB API key


## 📁 Project Structure

```
app/src/main/
├── java/edu/northeastern/group2_project/
│   ├── Activities/
│   │   ├── MainActivity.java          # Login and authentication
│   │   ├── HomeActivity.java          # Main event feed
│   │   ├── CreateEventActivity.java   # Event creation
│   │   ├── eventDetail.java           # Event details view
│   │   ├── ProfileActivity.java       # User profile management
│   │   └── SignUpActivity.java        # User registration
│   ├── Models/
│   │   ├── Event.java                 # Event data model
│   │   ├── Attendee.java              # Attendee information
│   │   └── UserLocalStorage.java      # Local data persistence
│   ├── Adapters/
│   │   ├── EventsAdapter.java         # Event list adapter
│   │   ├── AttendeeAdapter.java       # Attendee list adapter
│   │   └── ImageCarouselAdapter.java  # Image carousel adapter
│   └── Services/
│       ├── GeoapifyService.java       # Location services
│       └── GeoapifyClient.java        # API client
└── res/
    ├── layout/                        # UI layouts
    ├── drawable/                      # Icons and graphics
    └── values/                        # Strings, colors, and themes
```


## 👥 Team

**Group 2 Project** - Northeastern University
- Event management and social networking Android application
- Built with modern Android development practices
- Integrated with Firebase and Google services


**TrailConnect** - Connecting people through events, one trail at a time! 🎉
