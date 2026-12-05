<!-- ============================================================
     Pardeep Kumar | GitHub profile README
     Single file. No extra uploads needed.
     ============================================================ -->

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=250&section=header&text=Pardeep%20Kumar&fontSize=62&fontColor=ffffff&fontAlignY=36&animation=fadeIn&desc=React%20Native%20Developer%20%C2%B7%20Full-Stack%20Mobile%20Apps&descSize=20&descAlignY=58" alt="Pardeep Kumar banner" width="100%"/>

<a href="https://github.com/piyush22uk-cyber">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3200&pause=900&color=22D3EE&center=true&vCenter=true&width=760&height=50&lines=Building+mobile+apps+end+to+end;React+Native+%C2%B7+Expo+%C2%B7+Node.js+%C2%B7+MongoDB;Secure+auth+%C2%B7+Role-based+access+%C2%B7+Push+notifications;Open+to+a+Junior+Mobile+Developer+role" alt="Typing animation"/>
</a>

<br/><br/>

<a href="https://www.linkedin.com/in/pardeep-kumar-66aa67434"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
<a href="mailto:piyush22uk@gmail.com"><img src="https://img.shields.io/badge/Email-Get%20in%20touch-8b5cf6?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
<img src="https://img.shields.io/badge/Status-Open%20to%20work-22c55e?style=for-the-badge" alt="Open to work"/>
<img src="https://komarev.com/ghpvc/?username=piyush22uk-cyber&label=Profile%20views&color=8b5cf6&style=for-the-badge" alt="Profile views"/>

</div>

<br/>

---

## 👋 About me

I am **Pardeep Kumar**, a BCA graduate (2026) and a fresher React Native developer.

I learned mobile development by **building one complete product instead of many small tutorials**. That product is a full-stack e-commerce system with three connected parts: a customer app, an admin app and a REST backend. I designed, built and debugged all three.

What I focus on is the part that makes an app feel real, not just look good:

- 🔐 **Secure sign-in:** hashed passwords, JWT sessions, Google sign-in verified on the server
- 🧑‍⚖️ **Role-based access:** separate customer, admin and superadmin permissions
- 📦 **Reliable orders:** product and stock validation before an order is accepted
- 🔔 **Notifications:** customers and admins are told when something changes

> 🎯 **What I am looking for:** an entry-level **React Native / Junior Mobile App Developer** role where I can contribute to real features, learn from a team and grow fast.

<br/>

## ⚡ At a glance

<div align="center">

| 🎓 Education | 📱 Focus | 🧩 Projects | 📍 Availability |
|:---:|:---:|:---:|:---:|
| BCA, 2026 | React Native + Node.js | 3 connected repos | Open to junior roles |

</div>

<br/>

## 🧰 Tech stack

<div align="center">

<img src="https://skillicons.dev/icons?i=react,js,nodejs,express,mongodb,firebase,git,github,postman,vscode&perline=10" alt="Tech stack icons"/>

</div>

<br/>

| Area | What I use |
|:---|:---|
| 📱 **Mobile** | React Native, Expo, React Navigation, Components, Props, State, Hooks |
| 💬 **JavaScript** | ES6, arrays and loops, functions, `map()`, `filter()`, Promises, `async/await` |
| ⚙️ **Backend** | Node.js, Express.js, REST APIs, middleware, request and response handling, GET / POST / PUT / DELETE |
| 🗄️ **Database** | MongoDB, Mongoose, schemas, models, CRUD operations |
| 🔐 **Auth and security** | JWT, bcrypt password hashing, Firebase Google sign-in, server-side token verification |
| 🛠️ **Tools** | Git, GitHub, Postman, Axios, Multer, AsyncStorage, Expo Push Notifications |

<br/>

## 🏗️ System architecture

My main project is built as three independent parts that talk to each other over a REST API.

```mermaid
flowchart LR
    subgraph CLIENTS["📱 Mobile clients (React Native + Expo)"]
        direction TB
        C1["<b>CandyApp</b><br/>Customer app"]
        C2["<b>CandyAdminJS</b><br/>Admin app"]
    end

    subgraph API["⚙️ Backend (Node.js + Express)"]
        direction TB
        A1["Auth<br/>JWT · bcrypt · Firebase verify"]
        A2["Role-based<br/>authorization"]
        A3["Products · Stock<br/>Orders · Uploads"]
        A4["Notifications"]
        A1 --> A2 --> A3 --> A4
    end

    subgraph DB["🗄️ Database"]
        D1[("MongoDB<br/>via Mongoose")]
    end

    C1 -- "Axios · JWT" --> A1
    C2 -- "Axios · JWT" --> A1
    A3 <--> D1
    A4 -. "push" .-> C1
    A4 -. "push" .-> C2

    classDef client fill:#0f172a,stroke:#22d3ee,stroke-width:2px,color:#e2e8f0
    classDef api fill:#0f172a,stroke:#8b5cf6,stroke-width:2px,color:#e2e8f0
    classDef db fill:#0f172a,stroke:#34d399,stroke-width:2px,color:#e2e8f0
    class C1,C2 client
    class A1,A2,A3,A4 api
    class D1 db
```

<br/>

## 🔄 How an order flows through the system

```mermaid
sequenceDiagram
    autonumber
    actor U as Customer
    participant App as CandyApp
    participant API as Backend API
    participant DB as MongoDB
    participant Admin as CandyAdminJS

    U->>App: Sign in (email or Google)
    App->>API: Credentials or Firebase token
    API->>API: Verify token, create JWT
    API-->>App: JWT session
    App->>App: Save session in AsyncStorage

    U->>App: Add to cart and place order (Cash on Delivery)
    App->>API: POST order with JWT
    API->>DB: Validate product and stock
    DB-->>API: Stock OK
    API->>DB: Create order
    API-->>Admin: Notify new order
    API-->>App: Order confirmed

    Admin->>API: Update order status
    API->>DB: Save new status
    API-->>App: Notify customer
    App-->>U: Live order tracking
```

<br/>

## 🚀 Featured projects

<table>
<tr>
<td width="33%" valign="top">

### 🍬 CandyApp
**Customer mobile app**

A customer-facing shopping app, from sign-up to order tracking.

- Registration and login
- Google sign-in
- Product browsing by category
- Shopping cart
- Cash on Delivery checkout
- Order history and tracking
- API-connected notifications
- Session stored with AsyncStorage

**Stack:** `React Native` `Expo` `Axios` `AsyncStorage`

<a href="https://github.com/piyush22uk-cyber/CandyApp"><img src="https://img.shields.io/badge/View%20repository-22d3ee?style=for-the-badge&logo=github&logoColor=black" alt="CandyApp repo"/></a>

</td>
<td width="33%" valign="top">

### 🛠️ CandyAdminJS
**Admin mobile app**

A control panel for running the store from a phone.

- Product management
- Order management
- Customer viewing
- Order-status updates
- Notifications
- Admin and superadmin roles
- Screen-level permissions
- API integration

**Stack:** `React Native` `React Navigation` `REST API`

<a href="https://github.com/piyush22uk-cyber/CandyAdminJS"><img src="https://img.shields.io/badge/View%20repository-8b5cf6?style=for-the-badge&logo=github&logoColor=white" alt="CandyAdminJS repo"/></a>

</td>
<td width="33%" valign="top">

### 🔐 auth-api
**E-commerce backend**

The REST API that powers both apps.

- Registration and login
- JWT authentication
- Role-based authorization
- Firebase token verification
- Product and stock validation
- Order workflows
- Image uploads with Multer
- Customer and admin notifications

**Stack:** `Node.js` `Express.js` `MongoDB` `Mongoose`

<a href="https://github.com/piyush22uk-cyber/candyapp-customer-backend"><img src="https://img.shields.io/badge/View%20repository-f472b6?style=for-the-badge&logo=github&logoColor=black" alt="auth-api repo"/></a>

</td>
</tr>
</table>

<br/>

## 💡 What these projects show

| Skill | Where it shows up |
|:---|:---|
| Full-stack thinking | Two apps and one API designed to work together |
| Security basics | bcrypt hashing, JWT, Firebase token verification on the server |
| Access control | Admin and superadmin roles, screen permissions, role-based API authorization |
| Data integrity | Stock and product validation before orders are created |
| Real-world features | Image upload, push notifications, order tracking |
| Clean API use | Axios integration, stored sessions, REST conventions |

<br/>

## 🎓 Education

| Qualification | Institution | Result |
|:---|:---|:---|
| **Bachelor of Computer Applications (BCA)**, completed 2026 | University College, Chunni Kalan | 69.58% (2783 / 4000) |
| **Class 12**, Senior Secondary | Lala Lajpat Rai Senior Secondary School, PSEB | 327 / 500 (65.40%) |
| **Class 10**, Matriculation | Lala Lajpat Rai Senior Secondary School | 558 / 650 (85.85%) |

<sub>Final BCA degree certificate awaited.</sub>

<br/>

## 📚 How I learn

I learn by building, breaking and fixing. I practise JavaScript fundamentals, API request and response flow, authentication, database operations and Git / GitHub, and I practise explaining my project workflows clearly, the way I would in a technical interview.

<br/>

## 📊 GitHub activity

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=piyush22uk-cyber&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0d1117&title_color=22d3ee&icon_color=8b5cf6&text_color=c9d1d9&border_radius=14" height="175" alt="GitHub stats"/>
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=piyush22uk-cyber&layout=compact&theme=tokyonight&hide_border=true&bg_color=0d1117&title_color=22d3ee&text_color=c9d1d9&border_radius=14" height="175" alt="Top languages"/>

<br/>

<img src="https://streak-stats.demolab.com?user=piyush22uk-cyber&theme=tokyonight&hide_border=true&background=0D1117&ring=8B5CF6&fire=F472B6&currStreakLabel=22D3EE" height="170" alt="Streak stats"/>

<br/><br/>

<img src="https://github-readme-activity-graph.vercel.app/graph?username=piyush22uk-cyber&theme=tokyo-night&hide_border=true&bg_color=0d1117&color=22d3ee&line=8b5cf6&point=f472b6&area=true&area_color=8b5cf6" width="100%" alt="Contribution graph"/>

</div>

<br/>

## 📫 Let's connect

I would love to talk about junior mobile developer opportunities, or walk you through any of my projects.

<div align="center">

<a href="mailto:piyush22uk@gmail.com"><img src="https://img.shields.io/badge/piyush22uk%40gmail.com-8b5cf6?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
<a href="https://www.linkedin.com/in/pardeep-kumar-66aa67434"><img src="https://img.shields.io/badge/pardeep--kumar-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>

<br/><br/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=130&section=footer&animation=twinkling" alt="Footer wave" width="100%"/>

</div>
