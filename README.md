# Event Announcement Website 
<h3>Overview of Project</h3>
<l>The Event Announcement Website is a serverless web application developed using Amazon Web Services (AWS). The main purpose of this project is to provide a platform where users can view upcoming events, subscribe to event notifications through email, and create new events using an online form.

The project integrates five AWS services: Amazon S3, Amazon SNS, AWS Lambda, AWS IAM, and Amazon API Gateway.

Amazon S3 is used to host the frontend website and store event information in a JSON file. AWS Lambda handles the backend operations, API Gateway connects the frontend to the backend, Amazon SNS sends email notifications, and IAM manages permissions and security.

The application provides an easy way for event organizers to publish announcements and keep interested users informed about upcoming events.</l>

<h3>Architectural Diagram</h3><img width="783" height="312" alt="Architectural_Diagram" src="https://github.com/user-attachments/assets/59cbd882-4874-4396-989d-8cc1a45d900e" />
<h3>Services used:</h3>
<ul>
  <li><b>AWS S3</b>: Host the frontend and store event data in a JSON file.[Frontend Hosting & Storage]</li>
  <li><b>AWS SNS</b>: Manage email subscriptions and send event notifications.[Notifications]</li>
  <li><b>AWS Lambda</b>: Handle backend logic for creating events and managing subscriptions.[Backend Processing]</li>
  <li><b>AWS API Gateway</b>: Provide endpoints for frontend to communicate with backend services.[API Management]</li>
  <li><b>IAM Roles & Policies</b>: Secure access to AWS resources like S3 and SNS.[Permissions]</li>
</ul>
