Kreeda-Prerana – Sports Talent Scout App
Overview

Kreeda-Prerana is an Android-based sports talent identification application designed to help schools and physical education teachers track, monitor, and identify talented young athletes. The app focuses on rural and grassroots-level sports development by digitally recording student athletic performance and creating a long-term performance history.

The application helps teachers and coaches discover hidden sports talent and encourage students to improve through performance tracking, rankings, and milestone achievements.

Problem Statement

Many talented students in rural schools do not receive proper recognition because there is no structured system to record and monitor their sports performance. Physical education teachers often rely on manual observations, making it difficult to identify students with long-term athletic potential.

As a result, many young athletes lose opportunities to participate in district, state, or national-level competitions.

Kreeda-Prerana aims to bridge this gap by providing a digital sports scouting and performance tracking platform for schools.

Features
Athlete Profile Management
Create athlete profiles
Store student details such as:
Name
Age
Gender
Class
Primary sport
Track athlete progress over time

Performance Trial Logger
Record athletic performance tests
Stopwatch-based sprint timing
Distance measurement logging
Supports activities such as:
Running
Long Jump
High Jump
Kabaddi fitness drills
Athletics training

Talent Curve Analytics
Displays athlete performance history
Tracks improvement over multiple trials
Generates easy-to-understand progress graphs
Helps identify consistently improving athletes

Leaderboard System
School-level ranking system
Displays top-performing students
Encourages healthy sports competition
Automatic sorting based on best performance

Milestone Badge System
Awards achievement badges automatically
Examples:
“District Level Ready”
“State Potential Athlete”
“Sprint Champion”
Motivates students to improve performance

Batch Entry System
Allows teachers to add performance data for an entire class
Supports quick entry for up to 30 students
Reduces manual work during sports trials

Technologies Used
Kotlin
Android Studio
Jetpack Compose
Room Database
Firebase Authentication
Cloud Firestore
Gemini AI API
MPAndroidChart (for graphs)
Material Design Components

Application Flow
User logs into the application
Teacher creates athlete profiles
Performance trials are recorded
App stores athlete performance history
Talent Curve graph displays progress
Leaderboard ranks top athletes
Milestone badges are awarded automatically
AI assistant provides sports guidance and support

Technical Implementation
High-Precision Timer
Chronometer implementation for sprint timing
Accuracy up to two decimal places

Local Database Management
Room Database stores athlete records
Maintains performance history offline

Analytics & Ranking
Sorting algorithms generate leaderboards
Performance comparison between athletes

Graph Visualization
Talent Curve graphs show progress trends
Visual analysis of athlete improvement

Impact Goals
Rural Talent Identification
Discover hidden athletic talent in rural schools
Support grassroots-level sports development

Khelo India Support
Help identify athletes suitable for district and national academies
Create digital records for scouting programs

Physical Fitness Awareness
Encourage sports participation and fitness culture in schools

Equal Opportunity
Provide every student with a digital performance record
Ensure rural athletes gain visibility and recognition

Success Criteria
Timer accuracy up to two decimal places
Smooth batch entry for 30+ students
Clear and responsive Talent Curve graphs
Fast leaderboard generation
User-friendly interface for teachers and students
Secure athlete data management

Future Enhancements
AI-based talent prediction system
Multi-school competition tracking
Video performance analysis
Wearable fitness device integration
State-level athlete database
Coach recommendation system

app/
├── manifests/
├── kotlin+java/
│   └── com.example.kreedaprerana/
│       ├── data/
│       │   ├── local/
│       │   │   ├── dao/
│       │   │   ├── database/
│       │   │   └── entities/
│       │   │
│       │   ├── remote/
│       │   │   ├── firebase/
│       │   │   └── gemini/
│       │   │
│       │   └── repository/
│       │
│       ├── di/
│       │
│       ├── domain/
│       │   ├── model/
│       │   ├── repository/
│       │   └── usecase/
│       │
│       ├── network/
│       │
│       ├── ui/
│       │   ├── auth/
│       │   ├── athlete/
│       │   ├── batchentry/
│       │   ├── dashboard/
│       │   ├── leaderboard/
│       │   ├── milestones/
│       │   ├── navigation/
│       │   ├── onboarding/
│       │   ├── performance/
│       │   ├── profile/
│       │   ├── splash/
│       │   ├── statistics/
│       │   ├── talentcurve/
│       │   ├── chatbot/
│       │   ├── settings/
│       │   └── theme/
│       │
│       ├── util/
│       │   ├── constants/
│       │   ├── extensions/
│       │   └── validation/
│       │
│       ├── KreedaPreranaApp.kt
│       └── MainActivity.kt
│
├── res/
│   ├── drawable/
│   ├── mipmap/
│   ├── values/
│   └── xml/
│
└── Gradle Scripts/

git clone https://github.com/your-username/KreedaPrerana.git

Open Project
Open Android Studio
Click on Open
Select the cloned project folder

Sync Gradle
Allow Android Studio to download dependencies
Click Sync Project with Gradle Files if required

Demo Link
https://appetize.io/app/b_hrcjgn2jd4lgtxizc57cwk46eu

Login Page
![Home](images/Login.jpeg)

Home Screen
![Home](images/Home.jpeg)

TalentCurve Page
![Home](images/TalentCurve.jpeg)

LogTrial Page
![Home](images/LogTrial.jpeg)

Timer Page
![Home](images/Timer.jpeg)

Leadership Pgae
![Home](images/Leadership.jpeg)

---

## Future Improvements

- AI-based athlete performance prediction
- Multi-school competition management
- State and district level athlete database
- Wearable fitness tracker integration
- Video-based performance analysis
- Real-time coach and scout connectivity
- Cloud backup and synchronization
- Advanced analytics dashboard for coaches
- Multi-language support for rural schools
- Offline mode for low internet areas

---

## Impact Goals

- Identify hidden sports talent in rural schools
- Support grassroots sports development
- Encourage physical fitness and sports participation
- Create digital performance records for athletes
- Help students prepare for district and state competitions
- Support initiatives like Khelo India
- Promote equal opportunities for rural athletes

---

## Author

Akshitha K

---

## License

This project is developed for educational and internship evaluation purposes.
