# Event Announcement Website 
<h3>Overview of Project</h3>
<l>Develop an event announcement website that allows users to:</l>
<ul>
  <li>Subscribe to event notifications via email.</li>
  <li>View a list of events.</li>
  <li>Create new events through a form.</li>
</ul>
<h3>Architectural Diagram</h3><img width="783" height="312" alt="Architectural_Diagram" src="https://github.com/user-attachments/assets/59cbd882-4874-4396-989d-8cc1a45d900e" />
<h3>Services used:</h3>
<ul>
  <li><b>AWS S3</b>: Host the frontend and store event data in a JSON file.[Frontend Hosting & Storage]</li>
  <li><b>AWS SNS</b>: Manage email subscriptions and send event notifications.[Notifications]</li>
  <li><b>AWS Lambda</b>: Handle backend logic for creating events and managing subscriptions.[Backend Processing]</li>
  <li><b>AWS API Gateway</b>: Provide endpoints for frontend to communicate with backend services.[API Management]</li>
  <li><b>IAM Roles & Policies</b>: Secure access to AWS resources like S3 and SNS.[Permissions]</li>
</ul>
