# CS 651: Web Systems, Fall 2024 
## Project 2 - Proposal
## Group 5 - Nithish Kumar Venkatesan, Sailesh Kumar Kishorekumar Lekha

## Title: SmartLens AI 2.0 - Advanced Customer Behavior Analytics with Google Vision API

## Overview:
SmartLens AI 2.0 is a cloud-based Single Page Application (SPA) that leverages Google Cloud Run or Google App Engine (GAE) for deployment. Built using the ERN stack (Express, React, Node.js) with a Google Cloud database (Firestore/Datastore), the application allows users to log in via Facebook Authentication to retrieve their photos. Using the Google Vision API, the app analyzes these images to detect facial expressions for customer behavior analysis, extract text from product labels, and identify logos for brand engagement insights. This comprehensive solution provides retailers with real-time analytics on customer interactions and product visibility, helping businesses make data-driven decisions.


## Steps for Behavior Analytics Integration:
1.	Facial Expression Detection:
•	Goal: Analyze customer emotions (joy, anger, surprise) using Google Vision API’s Face Detection.
•	Usage: Helps identify how customers emotionally respond to products and optimize store layout or product placements based on emotional data.
2.	Label Detection:
•	Goal: Use OCR to extract product information from labels.
•	Usage: Provides insights into customer interaction with products, aiding in inventory management and targeted marketing.
3.	Logo Detection:
•	Goal: Identify brand logos in customer photos with Logo Detection.
•	Usage: Tracks brand visibility and customer engagement, informing marketing strategies for featured brands.
Each step feeds into the customer behavior analytics module, offering real-time data for informed decision-making in store optimization and marketing.

## Technology Stack:
1.	Google Vision API
	•	Official Documentation: [Google Vision API](https://cloud.google.com/vision/docs)
	•	API Key Setup: [Get Started with Vision API](https://cloud.google.com/vision/docs/setup)
2.	Facial Expression Detection (Face Detection)
	•	Documentation: [Google Vision API - Face Detection](https://cloud.google.com/vision/docs/detecting-faces)
3.	Label Detection (Text Detection for Product Info)
	•	Documentation: [Google Vision API - Text Detection (OCR)](https://cloud.google.com/vision/docs/ocr)
4.	Logo Detection
	•	Documentation: [Google Vision API - Logo Detection](https://cloud.google.com/vision/docs/detecting-logos)
5.	Google Cloud Firestore/Datastore
	•	Firestore Documentation: [Google Firestore Documentation](https://cloud.google.com/firestore/docs)
6.	React (Frontend)
7.	Google Cloud Platform: Service (PaaS) to deploy the backend and frontend, ensuring scalability and easy cloud management.
	•	Google Cloud Run: [Cloud Run Documentation](https://cloud.google.com/run/docs)
	•	Google App Engine (GAE): [GAE Documentation](https://cloud.google.com/appengine/docs)
By using these technologies, we can seamlessly integrate the Google Vision API for behavior analytics, deploy your solution on the cloud, and provide real-time insights on customer behavior.

## Output: 
The output of SmartLens AI 2.0 will provide real-time insights by analyzing customer photos using the Google Vision API. It detects facial expressions (joy, anger, surprise) to assess customer emotions, extracts text from product labels for product interaction insights and identifies brand logos for brand visibility metrics. These results are stored in Firestore or Datastore, enabling retailers to analyze customer behavior, optimize product placements, and improve marketing strategies based on real-time data.

## Interface: 
Login with Facebook:
<div align="center">
  <img width="400" alt="image" src="https://github.com/user-attachments/assets/acecc139-2346-4745-b5f4-cb73e2fc6318">
</div>

User Interface for importing image from Facebook and output of application:
<div align="center">
  <img width="400" alt="image" src="https://github.com/user-attachments/assets/a3c23d31-b994-496e-ad42-6d58525e3be6">
</div>

## Working UML:  
<div align="center">
  <img width="400" alt="image" src="https://github.com/user-attachments/assets/aa369789-4bda-4101-acda-2b102d9c7935">
</div>








