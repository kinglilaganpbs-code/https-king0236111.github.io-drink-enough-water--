# Drink Enough Water App

A water reminder and tracking app built with Android Jetpack Compose.

## Features

### Home Screen
- **Water Goal Setting**: Set your daily water consumption goal (default: 2500ml)
- **Progress Tracking**: Visual progress bar showing daily water consumption
- **Quick Add Buttons**: Add water in increments of 250ml, 500ml, 750ml, or 1000ml
- **Reset Function**: Reset today's progress
- **Achievement System**: Celebration when daily goal is reached
- **Data Persistence**: Progress and goals are automatically saved and restored when the app is reopened
- **Daily Reset**: Automatically resets to default goal (2500ml) and 0ml progress when a new day starts

### Notification Screen
- **Water Reminder Settings**: Set up water reminder alarms
- **Date and Time Selection**: Choose specific dates and times for reminders
- **Repeating Alarms**: Option to set daily repeating reminders
- **Test Notifications**: Test notification functionality
- **Alarm Management**: Cancel existing reminders

## Navigation

The app features a bottom navigation bar with:
- **Home Tab**: Water tracking and goal management
- **Notifications Tab**: Reminder settings and alarm management

### Navigation Bar Styling
- **Background Color**: White
- **Text and Icon Color**: Blue (both selected and unselected states)

## Technical Implementation

### Dependencies Added
- Navigation Compose: `androidx.navigation:navigation-compose:2.7.7`
- DataStore Preferences: `androidx.datastore:datastore-preferences:1.0.0`

### Files Created/Modified
- `MainActivity.kt`: Updated with bottom navigation implementation
- `HomeScreen.kt`: New file containing water tracking functionality with data persistence
- `NotificationScreen.kt`: New file containing reminder settings (moved from original MainActivity)
- `WaterDataStore.kt`: New file for data persistence using DataStore
- `build.gradle.kts`: Added navigation and DataStore dependencies

### Key Features
1. **Bottom Navigation**: White background with blue icons and text
2. **Home Screen**: Complete water tracking with goal setting and progress visualization
3. **Notification Screen**: All original reminder functionality preserved
4. **Modern UI**: Material Design 3 components with cards and proper spacing

## Usage

1. **Set Water Goal**: Tap "Edit" on the Home screen to set your daily water goal
2. **Track Water Intake**: Use the quick add buttons to log water consumption
3. **Monitor Progress**: View your daily progress with the visual progress bar
4. **Set Reminders**: Use the Notifications tab to set up water reminder alarms
5. **Test Notifications**: Use the test button to verify notification functionality

The app maintains all original functionality while adding a modern navigation structure and comprehensive water tracking features. 