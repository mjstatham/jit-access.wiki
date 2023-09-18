# Pub/Sub Integration
<li><a href="#overview">Overview</a></li>
<li><a href="#pubsub-integration-setup">Setup</a></li>
<li><a href="#pubsub-message-format">Message Structure</a></li>
<p></p>
 
## Overview
The Pub/Sub integration feature publishes certain JIT-Access events to a Pub/Sub topic.


These events can then be consumed by other applications in a decoupled manner allowing the JIT-Access to be extended to meet custom requirements without changing the core. For example you can publish events to your own internal chat or logging system based on your own code triggered by an event in Pub/Sub.


JIT-Access exposes the following events:
<table>
<tr>
<td><b>Event</b></td>
<td><b>Origin attribute value</b></td>
<td><b>Description</b></td>
</tr>
<tr>
<td>Approval</td>
<td>jit-approval</td>
<td>User requests peer-approval for a role.</td>
</tr>
<tr>
<td>Binding</td>
<td>jit-binding</td>
<td>Either, a user has approved themselves for a role and activated the binding, or a peer has approved a request for a role and activated the binding.</td>
</tr>
<tr>
<td>Error</td>
<td>jit-error</td>
<td>A logging error occurred.</td>
</tr>
<tr>
<td>Notification</td>
<td>jit-notification</td>
<td>A general purpose notification used to notify of an action, rather than event.</td>
</tr>
</table>


Each event is published via a Pub/Sub with an attribute named `origin`. Pub/Sub subscriptions can filter based on `origin` to receive only the events they are interested in. Please see Pub/Sub [documentation](https://cloud.google.com/pubsub/docs/subscription-message-filter) for more details.


It is recommended to create a subscriber per application to ensure that they work only on specific events. These can be deployed using Cloud Functions, Cloud Run or any other event driven framework compatible with Pub/Sub. It is recommended that each application uses a discrete service account with appropriate permissions.


To ensure least privilege access, assign the `roles/pubsub.subscriber` on the JIT-Access Pub/Sub topic to the subscriber service accounts. To make sure that the event messages are not changed or deleted, you should enable CMEK (Customer Managed Encryption Keys) on the topic when you create it. You should also give the subscriber service accounts permission to use the KMS key to decrypt, to be able to read the Pub/Sub messages.
## Pub/Sub Integration Setup
### Pub/Sub Topic Creation
Create a permanent Pub/Sub topic in the same project as JIT-Access application, there is no specific naming convention. If you wish to ensure non-repudiation of message contents then create the topic using CMEK and a dedicated KMS key.
### IAM Configuration
Update the IAM binding for the JIT-Access service account to allow it to publish messages to the newly created Pub/Sub topic. You can do this by granting the service account the `roles/pubsub.publisher` role, either on the topic resource itself or on the project that contains the topic.


If you have used CMEK then also grant the `roles/cloudkms.cryptoKeyEncrypter` to the service account.
### Update Application Configuration
Add an additional environment variables `TOPIC_NAME` which specifies the fully qualified Pub/Sub topics name, e.g.
```
- name: TOPIC_NAME
value: "projects/project-name/topics/jit-notifications"
```
### Pub/Sub Subscriber creation
Create Pub/Sub subscribers for each application which will consume messages from the JIT-Access pubsub using an appropriate filter, e.g. `(attributes.origin="jit-binding")`. Leave blank to create a subscription containing all messages.


## Pub/Sub Message Format
Events are sent using a generic JSON encoding using the following general format:
```
{
  "payload": {
    "role": "roles/browser", // requested iam role
    "user": "user@example.com", //requested user email
    "conditions": {},
    "approvals": {},
    "project_id": "my-project-id" // requested project ID
  }
}
```
### Binding Event
<b>Origin attribute:</b> `jit-binding`


The binding event contains details of the IAM condition used for the binding. This can be used for notification and logging purposes external to JIT-Access, or to delete the binding after expiry.


<b>Data attribute:</b>
```
{
  "payload": {
    "role": "roles/browser", // requested iam role
    "user": "user@example.com", //requested user email
    "conditions": {
      "expression": {
        "start": "2023-07-19T02:31:43Z", //binding start time in YYYY-MM-DDTHH:MM:SSZ
        "end": "2023-07-19T02:36:43Z" //binding end time in YYYY-MM-DDTHH:MM:SSZ
      },
      "title": "JIT-Access activation",
      "description": "approval type, justification"
    },
    "project_id": "my-project-id" // requested project ID
  }
}
```
### Approval Event
<b>Origin attribute:</b> `jit-approval`


The approval event contains details of the requested approvers as well as the unique activationURL for the approvers. This allows for approval events to be sent directly to approvers as well as email notifications.


<b>Data attribute:</b>
```
{
  "payload": {
    "role": "roles/browser", // requested iam role
    "user": "user@example.com", //requested user email
    "conditions": {
      "title": "JIT approval request",
      "description": "requesting approval, justification: message",
    },
    "approvals": {
      "activationExpiry": "2023-07-19T02:31:43Z", //activation expiry time in YYYY-MM-DDTHH:MM:SSZ
      "activationUrl": "https://jit.example.com/?activation=abcd", // url including json web token
      "duration": "PT15M", // requested access duration
      "requestPeers": [{
        "email": "peer@example.com" //peer user email
      }],
    },
    "project_id": "my-project-id" // requested project ID
  }
}
```
### Error Event
<b>Origin attribute:</b> `jit-error`


In the event that there is a problem logging the activity a message will be generated, allowing for an alert to be triggered into the failure.


<b>Data attribute:</b>
```
{
"payload": {
"role": "roles/browser", // requested iam role
"user": "user@example.com", //requested user email
"project_id": "my-project-id" // requested project ID
}
}
```

