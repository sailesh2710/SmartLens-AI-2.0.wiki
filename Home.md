# CS 651: Web Systems, Fall 2024 
## Project 2 - Proposal
## Group 5 - Nithish Kumar Venkatesan, Sailesh Kumar Kishorekumar Lekha

## Title: SmartLens AI 2.0 - Advanced Customer Behavior Analytics with Google Vision API

## Overview:
SmartLens AI 2.0 is a cloud-based service that automates customer behavior analysis by scraping public profiles based on name searches. Instead of user-provided input, the application uses web scraping to find public accounts, retrieve images, and analyze them using the Google Vision API. Built on the ERN stack (Express, React, Node.js) and deployed on Google Cloud Run or Google App Engine (GAE), the app processes these images to detect facial expressions, extract text from product labels, and identify logos. The analyzed data provides insights into common behaviors, brand engagement, and emotional patterns, helping businesses make data-driven decisions based on the compiled profiles. The results are stored in Google Firestore/Datastore for real-time reporting and analysis.


## Steps for Behavior Analytics Integration:
#### 1.	Facial Expression Detection:

  •	Goal: Analyze customer emotions (joy, anger, surprise) using Google Vision API’s Face Detection.

  •	Usage: Helps identify how customers emotionally respond to products and optimize store layout or product placements based on emotional data.

#### 2.	Label Detection:

  •	Goal: Use OCR to extract product information from labels.

  •	Usage: Provides insights into customer interaction with products, aiding in inventory management and targeted marketing.

#### 3.	Logo Detection:

  •	Goal: Identify brand logos in customer photos with Logo Detection.

  •	Usage: Tracks brand visibility and customer engagement, informing marketing strategies for featured brands.

#### 4. Web Scraping Algorithm for Public Profiles (Facebook and Social Media):

  •	Goal: Use web scraping to search for and extract public images from Facebook or other social media platforms based on user-specified names.

  •	Usage: Scrapes public profile images based on name searches using BeautifulSoup, Selenium, or Facebook Scraper tools.

Each step feeds into the customer behavior analytics module, offering real-time data for informed decision-making in store optimization and marketing.

## Technology Stack:
#### 1.	Google Vision API

•	Official Documentation: [Google Vision API](https://cloud.google.com/vision/docs)

•	API Key Setup: [Get Started with Vision API](https://cloud.google.com/vision/docs/setup)

#### 2.	Facial Expression Detection (Face Detection)

•	Documentation: [Google Vision API - Face Detection](https://cloud.google.com/vision/docs/detecting-faces)

#### 3.	Label Detection (Text Detection for Product Info)

•	Documentation: [Google Vision API - Text Detection (OCR)](https://cloud.google.com/vision/docs/ocr)

#### 4.	Logo Detection

•	Documentation: [Google Vision API - Logo Detection](https://cloud.google.com/vision/docs/detecting-logos)

#### 5.	Google Cloud Firestore/Datastore

•	Firestore Documentation: [Google Firestore Documentation](https://cloud.google.com/firestore/docs)

#### 6.	React (Frontend)

•	React Documentation: [ReactJS Official Docs](https://reactjs.org/docs/getting-started.html)

#### 7.	Google Cloud Platform: Service (PaaS) to deploy the backend and frontend, ensuring scalability and easy cloud management.

•	Google Cloud Run: [Cloud Run Documentation](https://cloud.google.com/run/docs)

•	Google App Engine (GAE): [GAE Documentation](https://cloud.google.com/appengine/docs)

#### 8. Web Scraping Algorithm for Public Profiles (Facebook and Social Media):
Documentation:
•	BeautifulSoup: [BeautifulSoup Documentation](https://www.crummy.com/software/BeautifulSoup/bs4/doc/)

•	Selenium: [Selenium Documentation](https://www.selenium.dev/documentation/)

•	Facebook Scraper (for extracting public profile data): [Facebook Scraper Documentation](https://pypi.org/project/facebook-scraper/)

By using these technologies, we can seamlessly integrate the Google Vision API for behavior analytics, deploy your solution on the cloud, and provide real-time insights on customer behavior.

## Output: 
The output of SmartLens AI 2.0 will deliver comprehensive customer behavior insights by analyzing public profile images scraped from the web using the Google Vision API. The system detects facial expressions (e.g., joy, anger, surprise) to assess general emotional trends, extracts text from product labels to identify commonly engaged products, and identifies brand logos to measure brand visibility and engagement. These insights, aggregated across public profiles with similar names, are stored in Firestore or Datastore for real-time analysis, enabling businesses to understand behavioral patterns, brand interactions, and emotional profiles. The data helps companies optimize product placements, refine marketing strategies, and enhance customer engagement by leveraging trends from publicly available data.

## Interface: 
#### Login with Facebook:
<div align="center">
  <img width="400" alt="image" src="https://github.com/user-attachments/assets/acecc139-2346-4745-b5f4-cb73e2fc6318">
</div>

#### Search Bar + Image Analysis:
<div align="center">
  <img width="600" alt="image" src="https://github.com/user-attachments/assets/13bcfacb-d8fe-4d64-b296-53786089e260">
</div>

#### User Interface for importing image from Facebook
<div align="center">
  <img width="500" alt="image" src="https://github.com/user-attachments/assets/b26eb53c-1ee0-4873-be7f-4f56dc542fea">
</div>


#### Compiled Output:
<div align="center">
  <img width="500" alt="image" src="https://github.com/user-attachments/assets/329b06e0-201e-49cc-90fc-39f23139c650">
</div>


## Working UML:  
<div align="center">
  <img width="400" alt="image" src="https://github.com/user-attachments/assets/550786c2-0852-41ba-88b3-e74afd538ff4">
</div>









