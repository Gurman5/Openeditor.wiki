[← Back to Home](Home)

## Purpose
I looked into how MemberPress handles redirects after a user gets access or completes the registration/payment process. The main question is whether we can send users to OpenEditor using the existing MemberPress setup instead of building a separate payment system inside OpenEditor.

-----

## Research Question
Can the user follow a flow like this?

**User → MemberPress/Stripe → Payment completed → OpenEditor**

-----

## What MemberPress Can Do
Unauthorized users

MemberPress has an Unauthorized Redirect option. If someone tries to access a protected page without the right access, they can be sent to another page instead of seeing the normal access-denied message.

For example:

User opens OpenEditor
↓
MemberPress checks their access
↓
No access
↓
User is sent to another page

The redirect can use a custom URL. MemberPress also warns that the redirect page should not itself be protected, otherwise it could cause a redirect loop.

-----

## Thank You Page
MemberPress also has a Thank You Page that users can see after they complete the registration process.

A custom Thank You Page can be set for a membership, so the user can be sent to a particular page after registering.

This means the flow could potentially be:

User completes payment/registration
↓
MemberPress finishes the registration
↓
Thank You Page
↓
OpenEditor

-----

## Possible OpenEditor Flow
Existing member

MemberPress login
↓
OpenEditor
↓
Upload manuscript

User without access

User opens OpenEditor
↓
MemberPress checks access
↓
No access
↓
Paid/registration page
↓
User completes payment
↓
MemberPress Thank You Page
↓
OpenEditor
↓
Upload manuscript

This would keep the payment and membership side in WordPress/MemberPress, instead of putting payment code into the Flask app.

-----

From the MemberPress documentation, the system already has options for:

Sending users away when they do not have access
Using a custom Thank You Page
Choosing a Thank You Page for a specific membership
Sending users to another page after registration

So there appears to be a way to handle the redirect part using the existing MemberPress setup.

We would not need to build a separate payment flow inside OpenEditor just to handle the redirect.

-----

The documentation explains what MemberPress can do, but it does not tell us how the OAPA setup is currently configured.
- Which MemberPress membership is being used for OpenEditor
- Where users currently go after payment
- Whether that page can send users to OpenEditor
- How the user's access/session is passed through to OpenEditor
- Whether OpenEditor is on the same WordPress site or a separate Flask URL
- What happens if payment succeeds but access is not available straight away

-----

## Result
Based on the research, MemberPress has the redirect features needed for this type of flow.

The main thing still to confirm is how OAPA's existing Stripe + MemberPress setup is configured and how that will connect to the OpenEditor URL.

For now, this looks more like a MemberPress/WordPress configuration task than something that needs a new payment system built inside OpenEditor.