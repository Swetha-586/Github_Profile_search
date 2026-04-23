# 🚀 GitHub Profile Search App

A simple and interactive **GitHub Profile Search Application** built using **HTML, Bootstrap, and JavaScript**. This project allows users to search for any GitHub username and instantly view their profile details along with their latest repositories.

---

## 📌 Features

* 🔍 Search for any GitHub user
* 👤 Display user profile (avatar, name, bio)
* 📊 Show followers, following, and repository count
* 📁 Display latest 5 repositories
* 🔗 Click on:

  * Profile card → Opens GitHub profile
  * Repository → Opens repo in new tab
* ⚠️ Error handling for invalid usernames
* 🎨 Clean UI using Bootstrap (no heavy CSS)

---

## 🛠️ Tech Stack

* **HTML**
* **Bootstrap 5**
* **JavaScript (ES6)**
* **GitHub REST API**

---

## 📂 Project Structure

```
project/
│── index.html
│── script.js
```

---

## ⚙️ How It Works

1. User enters a GitHub username
2. App calls:

   ```
   https://api.github.com/users/{username}
   ```
3. Displays user profile details
4. Then fetches repositories:

   ```
   https://api.github.com/users/{username}/repos
   ```
5. Displays latest 5 repositories dynamically

---

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/github-profile-search.git
```

### 2. Navigate to Project Folder

```bash
cd github-profile-search
```

### 3. Open in Browser

Simply open `index.html` in your browser.

---

## 💡 Example Usage

* Enter: `torvalds`
* View profile instantly
* Click profile → Opens GitHub page
* Click repos → Explore projects

---

## ⚠️ Limitations

* GitHub API rate limit (60 requests/hour without authentication)
* Shows only 5 repositories (can be extended)

---

## 🔥 Future Improvements

* ⏳ Add loading spinner
* 🌙 Dark/Light mode toggle
* 📜 Pagination for repositories
* 🔎 Live search (debounce)
* 📱 Better mobile responsiveness
* ⭐ Save search history

---

## 🤝 Contributing

Contributions are welcome!
Feel free to fork this repo and improve the project.

---

## 🙌 Acknowledgements

* GitHub API for providing public user data
* Bootstrap for UI components

---
