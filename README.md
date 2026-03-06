# Event Launch & Marketing Automation (V1)

This n8n workflow streamlines the event creation lifecycle by using a single form submission to publish an Eventbrite listing, a team calendar invite, and AI-generated marketing copy. It includes a built-in "Human-in-the-Loop" approval gate to ensure quality control before any public social media posts are live.

## 🚀 Quick Start

1. **Import**: Import the `Event_Launch.json` file into your n8n instance.
2. **Authenticate**: Connect your credentials for the five required services (see list below).
3. **Replace Placeholders**: Update the specific placeholder fields in the Gmail, Google Calendar, and Facebook nodes.
4. **Test**: Open the **n8n Form Trigger** URL, fill out the event details, and submit.
5. **Approve**: Check your email, review the AI-generated ad, and click the "Approve" button to go live.

---

## 🔑 Required Credentials

To activate the full automation, you must attach your own accounts to the following nodes:

* **Google Gemini (Google AI)**: Powers the "AI Brain" for copywriting.
* **Eventbrite (OAuth2)**: Manages the event shell and ticket classes.
* **Google Calendar (OAuth2)**: Handles internal team scheduling.
* **Gmail (OAuth2)**: Sends the approval bridge email.
* **Facebook Graph API (Access Token)**: Used to publish the approved ad copy to your Page.

---

## 📍 Action Items: Placeholder Checklist

Before running the workflow, manually update these specific nodes with your data:

1. **Gmail Node ("Send a message")**:
* Update the **Send To** field from `your.email@company.com` to the email of the person responsible for approving marketing copy.


2. **Facebook Graph API Node**:
* Update the **Node** endpoint from `/[YourPage]/feed` to your specific Facebook Page ID (e.g., `/123456789/feed`).


3. **Google Calendar Node**:
* The **Calendar** field is currently empty. You must select your specific calendar from the dropdown list to ensure the event is created on the correct schedule.


4. **Eventbrite Shell Node**:
* The URL defaults to `organizations[0]`. If your account manages multiple organizations, ensure the correct index is selected to avoid drafting the event in the wrong account.



---

## ⚠️ Known Limitations

* **Online Only**: This version is strictly configured for virtual events. The `online_event` flag is hardcoded to `true`.
* **Single-Step Approval**: The workflow follows a "First-to-Click" rule. If multiple people receive the approval email, the first person to click the link triggers the public post.
* **No "Reject" Path**: Currently, if you do not want to approve the ad, you must manually stop the execution in n8n.
* **Manual Page ID**: The Facebook Page ID must be manually entered into the node; it is not currently fetched dynamically.
* **Default Ticket Sales Window**: The tickets go up for sale on Eventbrite as soon as the event is published and end at the start of the event.

---

## 🛠️ How to Set Up Credentials

### 1. Facebook Access Token (The "Final Boss")

To post to a Facebook Page, you need a System User Page Access Token:

* Create an App in the Meta Developer Portal.
* Add the Facebook Login for Business product.
* In the Graph API Explorer, generate a token with `pages_manage_posts` and `pages_read_engagement` permissions.
* **Critical**: Use the "Access Token Tool" to extend this to a Long-Lived Token (60 days) to prevent the workflow from breaking.

### 2. Google AI (Gemini)

* Visit Google AI Studio.
* Generate an API Key and paste it into the n8n "Google Gemini" credential type.

### 3. Eventbrite / Google / Gmail

* Use the standard OAuth2 setup provided by n8n.
* Ensure you have enabled the Google Calendar API and Gmail API in your Google Cloud Console.

---

## 📈 Future Roadmap

* **In-Person Events**: Add physical venue creation logic and Google Maps address validation.
* **Instagram Integration**: Generate a post for Instagram.
* **Marketing Images**: Add image generation to accompany the social media captions.
* **Reject Button**: Add a "Reject/Edit" link in the approval email that sends the copy back to the AI for a rewrite.
* **Dynamic Organization Selector**: A dropdown to select which Eventbrite organization to use at the start of the workflow.
* **Custom Ticket Sale Window**: Customize Eventbrite sale start and end date and time.
