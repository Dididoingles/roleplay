##English Role-Play - Interactive Conversation Practice
Project Overview
English Role-Play is a web-based application designed to help Brazilian Portuguese speakers practice English conversation skills through realistic situational dialogues. The application uses speech recognition technology to evaluate pronunciation accuracy and provides immediate feedback to learners.

The project consists of six interactive conversation scenarios, each focusing on a different real-life situation, plus a home page for navigation.

##Live Demo
The application is hosted on GitHub Pages and can be accessed at:
https://dididoingles.github.io/roleplay/

Pages and Scenarios
Page	Filename	Scenario Description	Difficulty Level
Home	home.html	Main navigation page with search and filter functionality	-
Hotel	hotel.html	Checking into a hotel, receptionist interaction	Beginner
Restaurant	Restaurant.html	Ordering food, interacting with waitstaff	Beginner
Directions	directions.html	Asking for and giving directions on the street	Beginner
Shopping	Shopping.html	Buying clothes, asking about sizes and discounts	Intermediate
Airport	Airport.html	Airport check-in, baggage, and security procedures	Intermediate
Job Interview	Jobinterview.html	Professional interview questions and responses	Advanced
Features
Speech Recognition
Uses the Web Speech API (SpeechRecognition) for voice capture

Real-time transcription of user responses

Accuracy scoring based on word-by-word comparison

Text-to-Speech
Uses the Web Speech API (SpeechSynthesis) for audio playback

Students can listen to the target phrase and waiter lines

English pronunciation model with US English accent

Interactive Learning
Step-by-step conversation progression

Translation toggle for both waiter and student lines

Visual progress indicators showing completed steps

Final report with average accuracy score

User Interface
Dark theme design consistent across all pages

Responsive layout for desktop, tablet, and mobile devices

Search and filter functionality on the home page

Skeleton loading screens for improved perceived performance

Invisible scrollbars for cleaner appearance

Navigation
Back button on all practice pages

Direct links from home page cards to each scenario

WhatsApp contact link for additional support

Technology Stack
HTML5

CSS3 (Custom styles, no frameworks)

JavaScript (Vanilla)

Web Speech API (SpeechRecognition, SpeechSynthesis)

Lucide Icons (Icon library)

Google Fonts (Poppins)

Project Structure
text
roleplaycv/
├── home.html              # Main navigation page
├── hotel.html             # Hotel check-in scenario
├── Restaurant.html        # Restaurant ordering scenario
├── directions.html        # Asking directions scenario
├── Shopping.html          # Shopping scenario
├── Airport.html           # Airport check-in scenario
├── Jobinterview.html      # Job interview scenario
├── wallpaper.png          # Background image
├── favicon1.png           # Favicon
└── README.md              # This file

Design System
Color Palette
Color	Hex	Usage
Mars Red	#c20000	Primary buttons, hover states, active elements
Dark Red	#a30000	Hover states
Black	#000000	Body background
Card Black	#0a0a0a	Card backgrounds
Hover Black	#141414	Card hover, input backgrounds
Border Gray	#1a1a1a	Borders, dividers
Difficulty Level Colors
Level	Color	Hex	Badge Background
Beginner	Rose 400	#ff4040	rgba(255,64,129,0.15)
Intermediate	Rose 500	#ff809c	rgba(255,128,171,0.15)
Advanced	Rose 600	#f8bbd0	rgba(248,187,208,0.15)
Typography
Font Family: Poppins

Weights: 300, 400, 500, 600, 700, 800

Responsive Breakpoints
Breakpoint	Layout Changes
< 380px	Smaller fonts, reduced padding
< 480px	Compact filters
< 640px	Single column layout, reduced padding
640px+	Grid 2 columns
768px+	Search bar and filters inline
1024px+	Grid 3 columns
How It Works
User selects a scenario from the home page

Conversation steps are displayed sequentially

User listens to the waiter's line (optional)

User records their response using the microphone button

Speech recognition converts speech to text

Accuracy score is calculated comparing spoken words to the target phrase

Feedback is provided based on the accuracy percentage

Progress is tracked with visual step indicators

Final report shows average performance across all steps

Accuracy Scoring System
Score Range	Feedback Message
100%	Perfect! Excellent!
80-99%	Great job! Very close!
70-79%	Good! You can continue.
50-69%	Try again. Listen carefully.
0-49%	Practice one more time.
Browser Compatibility
The application requires a browser that supports the Web Speech API. Recommended browsers:

Google Chrome (desktop and mobile)

Microsoft Edge

Safari (limited speech recognition support)

Note: Speech recognition may not work in all browsers or on all devices. Users are advised to use Chrome or Edge for the best experience.

Known Limitations
Speech recognition accuracy may vary due to accents, background noise, or hesitation in speech

The Web Speech API is not supported in all browsers

Some devices may require permission to access the microphone

Internet connection is required for font loading and icon libraries

Future Improvements
Add more conversation scenarios

Implement user accounts to track progress over time

Add vocabulary lists for each scenario

Include grammar explanations for target phrases

Add offline support for improved accessibility

Credits
Developed by: @dicarvalho.prof

Year: 2026

License
This project is for educational purposes. All rights reserved.

Contact
For questions, suggestions, or support:

WhatsApp: https://wa.me/5516993272278
