**Application Name:** Conduit (RealWorld App)

**Description:**
Conduit is a social publishing platform where users can create accounts, write articles, follow other users, and engage through comments. It functions as a community-driven medium for sharing knowledge and opinions.

---

### Functional Overview

**1. User Accounts**

* Users can register by providing a username, email, and password.
* Users can log in using their email and password.
* Authenticated users receive a session token for accessing protected actions.
* Users can view and update their profile information, including bio and profile image.
* Users can follow or unfollow other users.

**2. Articles**

* Authenticated users can create new articles containing a title, description, body, and tags.
* Users can edit or delete only their own articles.
* Each article has a unique slug generated from its title.
* Articles display the author’s profile, publication date, and favorited count.
* Articles can be favorited or unfavorited by authenticated users.
* The article feed supports pagination.

**3. Comments**

* Authenticated users can post comments on articles.
* Comments include the author’s profile, timestamp, and body text.
* Users can delete only their own comments.
* Comments are listed in reverse chronological order.

**4. Feeds and Discovery**

* A global feed lists all published articles sorted by recency.
* An authenticated user’s personalized feed lists articles from followed users.
* Users can filter articles by tag.
* Popular tags are displayed to help discover content.

**5. Profiles and Following**

* Each user has a public profile showing their username, bio, and articles.
* Authenticated users can follow or unfollow profiles to curate their personal feed.
* The following relationship is bidirectionally tracked (follower and followee).

**6. Tags**

* Each article can include multiple tags.
* Tags are used to organize and filter content.
* A list of the most used tags is accessible for exploration.

**7. Settings and Preferences**

* Authenticated users can update their email, username, bio, and password.
* Users can upload or update a profile image.
* Settings changes immediately affect the profile and user experience.

---

**Goal:**
Provide a fully functional social publishing experience combining article creation, discovery, and interaction between authenticated users within a clean and intuitive environment.
