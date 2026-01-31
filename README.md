# Healthcare Appointment Booking UI

A complete, production-quality healthcare appointment booking system built with pure HTML, CSS, and Vanilla JavaScript. This is a frontend-only application that uses LocalStorage for data persistence.

## 🎯 Project Overview

This application allows users to:
- Browse and view available doctors
- Select appointment dates using an interactive calendar
- Choose from available time slots
- Book appointments
- View appointment history
- Cancel appointments

## ✨ Features

### 1. Doctor Listing (`index.html`)
- Responsive card-based layout displaying all available doctors
- Shows doctor name, specialization, and experience
- "Book Appointment" button for each doctor
- Mobile-first responsive design

### 2. Appointment Booking (`book.html`)
- **Doctor Details Display**: Shows selected doctor information
- **Interactive Calendar**:
  - Month navigation (previous/next)
  - Past dates are disabled
  - Selected date is highlighted
  - Keyboard accessible
- **Time Slot Selection**:
  - Organized by Morning, Afternoon, and Evening
  - Already booked slots are disabled
  - Visual feedback for selected slots
  - Real-time availability checking
- **Booking Confirmation**: Validates selections and saves appointments

### 3. Appointment History (`history.html`)
- Lists all booked appointments
- Shows appointment details:
  - Doctor name and specialization
  - Date and time
  - Status (Confirmed/Cancelled)
- Cancel appointment functionality
- Empty state message when no appointments exist

## 🛠️ Tech Stack

- **HTML5**: Semantic elements for accessibility
- **CSS3**: Mobile-first responsive design with Flexbox/Grid
- **Vanilla JavaScript**: No frameworks or libraries
- **LocalStorage**: Client-side data persistence

## 📁 Folder Structure

```
Healthcare Appointment/
│
├── index.html          # Doctor listing page
├── book.html           # Appointment booking page
├── history.html        # Appointment history page
│
├── styles.css          # Global stylesheet
│
├── data.js             # Doctor data storage
├── index.js            # Doctor listing logic
├── book.js             # Booking and calendar logic
├── history.js          # Appointment history logic
│
└── README.md           # Project documentation
```

## 🚀 How to Run

1. **Clone or download** this project to your local machine

2. **Open the project** in your preferred code editor

3. **Start a local server** (required for proper functionality):
   
   **Option 1: Using Python**
   ```bash
   # Python 3
   python -m http.server 8000
   
   # Python 2
   python -m SimpleHTTPServer 8000
   ```

   **Option 2: Using Node.js (http-server)**
   ```bash
   npx http-server -p 8000
   ```

   **Option 3: Using VS Code Live Server**
   - Install the "Live Server" extension
   - Right-click on `index.html` and select "Open with Live Server"

4. **Open your browser** and navigate to:
   ```
   http://localhost:8000
   ```

5. **Start booking appointments!**

> **Note**: Opening HTML files directly in the browser (file:// protocol) may cause issues with LocalStorage and URL parameters. Always use a local server.

## 🎨 Design Features

### Healthcare Theme
- Clean white background
- Blue accent colors (#2563eb)
- Professional and medical-friendly aesthetic

### Responsive Design
- **Mobile-first approach**: Optimized for small screens first
- **Breakpoints**:
  - Mobile: < 768px (single column layout)
  - Tablet: 768px - 1023px (2 column layout)
  - Desktop: ≥ 1024px (3 column layout)

### Accessibility
- Semantic HTML elements (`<header>`, `<main>`, `<section>`, `<article>`)
- ARIA labels for interactive elements
- Keyboard navigation support
- Visible focus states
- Screen reader friendly

### User Experience
- Smooth transitions and hover effects
- Loading states
- Empty states with helpful messages
- Success and error notifications
- Touch-friendly buttons for mobile

## 📊 Data Structure

### Doctor Object
```javascript
{
  id: 1,
  name: "Dr. Sarah Johnson",
  specialization: "Cardiologist",
  experience: "15 years",
  availableSlots: {
    morning: ["09:00 AM", "10:00 AM", "11:00 AM"],
    afternoon: ["02:00 PM", "03:00 PM", "04:00 PM"],
    evening: ["06:00 PM", "07:00 PM"]
  }
}
```

### Appointment Object
```javascript
{
  id: "apt-1234567890-abc123",
  doctorId: 1,
  doctorName: "Dr. Sarah Johnson",
  doctorSpecialization: "Cardiologist",
  date: "2024-01-15",
  timeSlot: "10:00 AM",
  status: "Confirmed",
  createdAt: "2024-01-10T10:30:00.000Z"
}
```

## 🔧 Key Functionalities

### Calendar Logic
- Generates calendar for current month
- Disables past dates
- Allows single date selection
- Highlights selected date
- Month navigation

### Booking Logic
- Validates date and time slot selection
- Checks for slot availability
- Prevents double-booking
- Stores appointments in LocalStorage
- Generates unique appointment IDs

### History Logic
- Fetches appointments from LocalStorage
- Displays appointments sorted by date (newest first)
- Allows cancellation of confirmed appointments
- Updates appointment status

## 🧪 Testing

To test the application:

1. **Book an appointment**:
   - Select a doctor from the home page
   - Choose a date (future date only)
   - Select an available time slot
   - Confirm the booking

2. **View history**:
   - Navigate to the History page
   - Verify your appointment appears

3. **Cancel an appointment**:
   - Click "Cancel Appointment" on a confirmed appointment
   - Confirm the cancellation
   - Verify the status updates

4. **Test double-booking prevention**:
   - Try booking the same doctor, date, and time slot twice
   - The second booking should be prevented

## 📱 Browser Compatibility

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 🔒 Data Persistence

All data is stored in the browser's LocalStorage:
- **Key**: `appointments`
- **Format**: JSON array of appointment objects
- **Persistence**: Data persists across browser sessions
- **Limitation**: Data is browser-specific (not synced across devices)

## 🎯 Future Enhancements (Optional)

Potential improvements for future versions:
- Search and filter doctors
- Doctor availability calendar
- Appointment reminders
- Email notifications
- Multiple appointment booking
- Appointment rescheduling
- Doctor profiles with images
- Rating and reviews

## 📝 Notes

- This is a **frontend-only** application
- No backend server is required
- All data is stored locally in the browser
- Data will be lost if browser cache is cleared
- For production use, integrate with a backend API

## 👨‍💻 Development

### Code Structure
- **Separation of Concerns**: HTML, CSS, and JavaScript are in separate files
- **Modular JavaScript**: Each page has its own JavaScript file
- **Well-commented**: Code includes helpful comments
- **ES6+ Features**: Uses modern JavaScript syntax

### Best Practices
- Semantic HTML5
- Mobile-first CSS
- Accessible design patterns
- Error handling
- Input validation
- User feedback

## 📄 License

This project is open source and available for educational purposes.

---

**Built  using pure HTML, CSS, and JavaScript**
