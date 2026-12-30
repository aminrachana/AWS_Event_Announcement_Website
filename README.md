# Event Announcement Website 
<h3>Overview of Project</h3>
<p>The Event Announcement Website is a serverless web application developed using Amazon Web Services (AWS). The main purpose of this project is to provide a platform where users can view upcoming events, subscribe to event notifications through email, and create new events using an online form.</p>

<p>The project integrates five AWS services: Amazon S3, Amazon SNS, AWS Lambda, AWS IAM, and Amazon API Gateway.</p>

<p>Amazon S3 is used to host the frontend website and store event information in a JSON file. AWS Lambda handles the backend operations, API Gateway connects the frontend to the backend, Amazon SNS sends email notifications, and IAM manages permissions and security.</p>

<p>The application provides an easy way for event organizers to publish announcements and keep interested users informed about upcoming events.</p>

<h3>Architectural Diagram</h3><img width="783" height="312" alt="Architectural_Diagram" src="https://github.com/user-attachments/assets/59cbd882-4874-4396-989d-8cc1a45d900e" />

<h3>Objectives of the Project</h3>
<ul>
  <li>Develop a cloud-based event announcement website.</li>
  <li>Allow users to subscribe to event notifications using their email addresses.</li>
  <li>Display a list of upcoming events with their details.</li>
  <li>Allow administrators or organizers to create new events through a form.</li>
  <li>Store event information in a JSON file inside Amazon S3.</li>
  <li>Automatically send email notifications when a new event is created.</li>
  <li>Implement a serverless architecture using AWS services.</li>
</ul>

<h3>Services used:</h3>
<ol>
  <li><b>AWS S3 (Simple Storage Service)</b>:</li>
  Amazon S3 performs two important functions in this project:
  <ul>
    <li><b>Website hosting:</b> Stores and hosts frontend files such as HTML, CSS, and JavaScript.</li>
    <li><b>Event data storage:</b> Stores event information in a JSON file, such as events.json.</li>
  </ul>
  Whenever a new event is created, the Lambda function updates the JSON file in S3.
  <li><b>AWS SNS</b>: Manage email subscriptions and send event notifications.[Notifications]</li>
  <li><b>AWS Lambda</b>: Handle backend logic for creating events and managing subscriptions.[Backend Processing]</li>
  <li><b>AWS API Gateway</b>: Provide endpoints for frontend to communicate with backend services.[API Management]</li>
  <li><b>IAM Roles & Policies</b>: Secure access to AWS resources like S3 and SNS.[Permissions]</li>
</ol>


