# 👥 Group Finder For Students 

A modern, responsive, and interactive web application designed to help students seamlessly form project groups while strictly enforcing academic rules and validation limits.

🌍 **Live Application:** [Click here to access the Group Finder](https://sunsum24.github.io/group-finder.test/)

---

## ✨ Features

- **Strict Data Validation:** Ensures only real, correctly formatted student data enters the system.
- **Unique Verification:** Prevents duplicate Names and Index Numbers across the entire database.
- **Live Group Tracking:** Instantly updates member counts and gender quotas in real-time.
- **Smart Auto-Locking:** Groups automatically lock when they reach 5 members and meet the 2-female requirement.
- **Mobile Responsive:** Designed to look and work perfectly on phones, tablets, and laptops.

---

## 🎓 For Students: How to Join a Group

1. **Visit the Link:** Open the live application on your phone or computer.
2. **Register:** Fill in your details exactly as required:
   - **Full Name:** Must be letters and spaces only (10–100 characters). Do not use numbers or symbols.
   - **Index Number:** Must follow the exact format: `UEB` + 7 digits (e.g., `UEB1234524`).
   - **Sex:** Select Male or Female.
   - **Phone Number:** Must be exactly 10 digits and start with 0 (e.g., `0244123456`).
3. **Choose a Group:** Browse the available groups. You can use the search bar or filters to find groups that need members.
4. **Join:** Click the **Join** button. 
5. **Locked Groups:** Once a group reaches 5 members and has at least 2 females, it will automatically lock 🔒. You cannot leave or join a locked group.

*(Note: If you make a mistake or want to switch groups before it locks, click "Leave" and join a different one. You can only be in one group at a time).*

---

## 🛡️ System Rules & Constraints

To ensure fairness and meet project requirements, the system enforces the following rules:
- **Exactly One Group:** A student can only belong to one group at a time.
- **Maximum Capacity:** No group can exceed 5 members.
- **Gender Quota:** Every group must have at least 2 females.
- **Auto-Lock:** Groups that reach 5 members and satisfy the gender quota are permanently locked.

---

## 🛠️ Technology Stack

- **Frontend:** HTML5, CSS3, Vanilla JavaScript.
- **Database:** Google Firebase (Firestore) for real-time data syncing.
- **Authentication:** Firebase Anonymous Auth (secure, no password required for students).
- **Hosting:** GitHub Pages.

---

## 🔒 Security & Data Privacy

- **Strict Rules:** Firestore security rules prevent data tampering and unauthorized deletions.
- **API Security:** The Firebase API key is restricted to the official GitHub Pages domain to prevent abuse.
- **Data Usage:** Student data (Name, Index, Phone, Sex) is collected purely for group formation and academic administration.

---

## 🧑‍💻 Developer Setup (For Maintainers)

If you are maintaining this repository:
- **Adding a New Cohort:** To reset the system for a new semester, log into the Firebase Console and delete the collections. The app will automatically reseed with 40 empty groups on the next load.
- **Pulling Data:** You can download student data as a CSV or JSON file by accessing the Firebase Firestore console and using the "Export" feature.

---
## ❗⚠️ DISCLAIMER.
Some lines of code, logics and other resources were resorted to. As a result, I do not own full ownership of some elements in the app. 

*Built with ❤️ to make group work easier.*
