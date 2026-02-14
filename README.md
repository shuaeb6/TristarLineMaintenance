# Tristar Line Maintenance - Aircraft Maintenance Management System

A comprehensive Flutter-based mobile application for managing aircraft maintenance operations, work orders, and technician assignments for Tristar Aviation Services.

## 📱 Screenshots
> Add screenshots here

## 🎥 Demo
> Add demo video/GIF here

## 📖 Description

Tristar Line Maintenance is a specialized mobile application designed for aviation maintenance operations. The app streamlines the entire maintenance workflow, from work order creation to completion tracking, enabling maintenance teams to efficiently manage aircraft servicing, inspections, and repairs. The system integrates with backend databases to provide real-time updates and comprehensive reporting capabilities.

## ✨ Features

### Core Features
- **Work Order Management**: Create, assign, and track maintenance work orders
- **Aircraft Database**: Comprehensive aircraft information and maintenance history
- **Technician Assignment**: Assign work orders to qualified technicians
- **Real-time Updates**: Instant synchronization across all devices
- **Calendar View**: Schedule and view maintenance tasks on calendar
- **Document Management**: Upload and manage maintenance documents, reports, and certificates
- **Photo Documentation**: Capture and attach photos of maintenance work
- **Defect Reporting**: Log and track aircraft defects and discrepancies
- **Excel Reports**: Generate and export detailed Excel reports
- **PDF Generation**: Create PDF reports for maintenance records
- **Offline Mode**: Work offline with automatic sync when connected
- **Search & Filter**: Quick search and filter for aircraft, work orders, and technicians

### Authentication & Security
- **Firebase Authentication**: Secure user authentication
- **Role-based Access**: Different permissions for administrators and technicians
- **Data Encryption**: Secure storage of sensitive maintenance data

### Data Management
- **Cloud Firestore**: Real-time database synchronization
- **MongoDB Integration**: Backend database integration
- **Local Storage**: Offline data persistence
- **File Management**: Document and image storage with AWS S3

## 🛠 Tech Stack

- **Framework**: Flutter 3.7+
- **Language**: Dart
- **State Management**: Provider
- **Backend Services**:
  - Firebase (Authentication, Firestore, Storage)
  - MongoDB (Main database)
  - AWS S3 (File storage)
- **Database**: Cloud Firestore, MongoDB
- **Networking**: HTTP client, Dio
- **Local Storage**: Shared Preferences
- **UI Components**: 
  - Flutter Typeahead (Autocomplete)
  - Table Calendar (Schedule view)
  - Image Picker (Photo documentation)
- **Reports**:
  - Excel package (Excel generation)
  - PDF package (PDF reports)
  - Printing package (Print functionality)
- **File Handling**: File Picker, Path Provider, Flutter Image Compress

## 🏗 Architecture

### Project Structure
```
lib/
├── models/          # Data models (Aircraft, WorkOrder, Technician)
├── screens/         # UI screens
│   ├── dashboard/   # Main dashboard
│   ├── work_orders/ # Work order management
│   ├── aircraft/    # Aircraft information
│   └── reports/     # Report generation
├── services/        # API and business logic
│   ├── auth/        # Authentication services
│   ├── database/    # Database operations
│   └── storage/     # File storage services
├── widgets/         # Reusable components
└── utils/           # Helper functions
```

### Backend Architecture
- **Firebase** for authentication and real-time updates
- **Cloud Firestore** for structured data
- **MongoDB** for complex queries and analytics
- **AWS S3** for document and image storage

### Key Design Patterns
- Repository Pattern for data access
- Provider Pattern for state management
- Singleton Pattern for service classes

## 👨‍💻 My Role & Contributions

**Position**: Lead Developer & System Architect

### Key Responsibilities
- Designed complete application architecture for aviation maintenance workflows
- Developed intuitive UI/UX for maintenance technicians and supervisors
- Integrated multiple backend services (Firebase, MongoDB, AWS)
- Implemented real-time work order tracking and updates
- Built comprehensive reporting system with Excel and PDF generation
- Created offline-first architecture for unreliable network environments
- Designed and implemented role-based access control system

### Technical Contributions
- Architected scalable multi-database backend system
- Implemented efficient image compression for documentation
- Built calendar-based scheduling system
- Developed autocomplete search for quick aircraft lookup
- Created data synchronization between Firebase and MongoDB
- Implemented secure document management system

## 🚀 Getting Started

### Prerequisites
```bash
flutter --version  # Flutter 3.7 or higher
dart --version     # Dart 3.7 or higher
```

### Installation

1. Clone the repository
```bash
git clone https://github.com/yourusername/tristar-line-maintenance.git
cd tristar-line-maintenance
```

2. Install dependencies
```bash
flutter pub get
```

3. Configure environment variables
Create a `.env` file in the root directory with your credentials

4. Set up Firebase
- Add `google-services.json` (Android)
- Add `GoogleService-Info.plist` (iOS)

5. Run the app
```bash
flutter run
```

## 📝 Environment Setup

Create a `.env` file:
```env
MONGODB_URI=your-mongodb-uri
AWS_ACCESS_KEY=your-aws-access-key
AWS_SECRET_KEY=your-aws-secret-key
AWS_BUCKET_NAME=your-bucket-name
AWS_REGION=your-region
```

## 📦 Dependencies

Key dependencies:
- `firebase_core: ^3.7.0` - Firebase initialization
- `firebase_auth: ^5.3.2` - Authentication
- `cloud_firestore: ^5.3.0` - Real-time database
- `mongo_dart: ^0.10.3` - MongoDB integration
- `http: ^1.2.2` - HTTP client
- `provider: ^6.0.5` - State management
- `flutter_typeahead: ^5.2.0` - Autocomplete search
- `table_calendar: ^3.1.2` - Calendar view
- `image_picker: ^1.0.4` - Photo capture
- `excel: ^2.0.0` - Excel report generation
- `pdf: ^3.10.8` - PDF generation
- `printing: ^5.13.1` - Print functionality
- `aws_client: ^0.6.0` - AWS integration
- `file_picker: ^8.1.2` - File selection
- `flutter_image_compress: ^2.4.0` - Image optimization

## 🔐 Security Features

- Firebase authentication with role-based access
- Encrypted data transmission
- Secure file storage with AWS S3
- Input validation and sanitization
- Device-specific authentication tokens

## 📊 Performance Optimization

- Image compression before upload
- Lazy loading of data
- Efficient database queries
- Offline-first architecture
- Background synchronization

## 🛫 Industry Compliance

- Follows aviation maintenance standards
- Maintains comprehensive audit trails
- Supports regulatory reporting requirements
- Document retention and archival system

## 🤝 Contributing

Contributions are welcome! Please follow these guidelines:
1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Open a Pull Request

## 📄 License

This project is licensed under the Apache License 2.0 - see the [LICENSE](../LICENSE) file for details.

## 📧 Contact

**Developer**: Shoeb
**Project Link**: [https://github.com/yourusername/tristar-line-maintenance](https://github.com/yourusername/tristar-line-maintenance)

---

Built with ❤️ for Aviation Maintenance Excellence
