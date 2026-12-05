<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&color=0b1020&height=210&section=header&text=PARDEEP%20KUMAR&fontSize=54&fontColor=f1f5f9&fontAlignY=44&desc=React%20Native%20Developer%20%C2%B7%20Mobile%20%2B%20REST%20API&descSize=19&descColor=94a3b8&descAlignY=66" width="100%" alt="Pardeep Kumar, React Native Developer"/>

<sub>BCA 2026 &nbsp;·&nbsp; Fresher &nbsp;·&nbsp; Open to junior mobile developer roles</sub>

<br/><br/>

<a href="mailto:piyush22uk@gmail.com"><img src="https://img.shields.io/badge/Email-piyush22uk@gmail.com-0f172a?style=flat-square&logo=gmail&logoColor=EA4335" alt="Email"/></a>
<a href="https://www.linkedin.com/in/pardeep-kumar-66aa67434"><img src="https://img.shields.io/badge/LinkedIn-Pardeep%20Kumar-0f172a?style=flat-square&logo=linkedin&logoColor=0A66C2" alt="LinkedIn"/></a>
<a href="https://github.com/piyush22uk-cyber"><img src="https://img.shields.io/badge/GitHub-piyush22uk--cyber-0f172a?style=flat-square&logo=github&logoColor=white" alt="GitHub"/></a>

</div>

<br/>

## ◆ Summary

I build **mobile apps together with the APIs behind them**. My main project is a complete e-commerce system that I designed and built end to end: a **customer app**, an **admin app** and a **REST backend** with authentication, role-based access, stock validation, order workflows and notifications.

I am looking for an **entry-level React Native / Junior Mobile App Developer** role, where I can contribute to production features and learn from an experienced team.

<br/>

<table>
<tr>
<td align="center" width="25%"><b>2</b><br/><sub>Mobile apps</sub></td>
<td align="center" width="25%"><b>1</b><br/><sub>REST API</sub></td>
<td align="center" width="25%"><b>3</b><br/><sub>User roles</sub></td>
<td align="center" width="25%"><b>BCA 2026</b><br/><sub>Graduate</sub></td>
</tr>
</table>

<br/>

## ◆ What I bring to a team

| | |
|:---|:---|
| **Full-stack ownership** | I have built the mobile client, the API and the database layer of one product, so I understand how a change on one side affects the other. |
| **Security by default** | Passwords are hashed, sessions use JWT, and Google sign-in tokens are verified on the server instead of being trusted from the client. |
| **Correct business logic** | Orders are only accepted after product and stock validation, and order status moves through a defined workflow. |
| **Access control** | Customer, admin and superadmin roles are enforced in the API and reflected in screen-level permissions in the admin app. |
| **Communication** | I practise explaining my project workflows clearly, the way I would in a technical interview or a code review. |

<br/>

## ◆ Technical skills

| | | |
|:---|:---|:---|
| **Mobile** | <img src="https://img.shields.io/badge/React%20Native-0f172a?style=flat-square&logo=react&logoColor=61DAFB"/> <img src="https://img.shields.io/badge/Expo-0f172a?style=flat-square&logo=expo&logoColor=white"/> <img src="https://img.shields.io/badge/React%20Navigation-0f172a?style=flat-square&logo=react&logoColor=a78bfa"/> | Components, props, state, hooks |
| **Language** | <img src="https://img.shields.io/badge/JavaScript-0f172a?style=flat-square&logo=javascript&logoColor=F7DF1E"/> | ES6, `map()`, `filter()`, Promises, `async/await` |
| **Backend** | <img src="https://img.shields.io/badge/Node.js-0f172a?style=flat-square&logo=nodedotjs&logoColor=5FA04E"/> <img src="https://img.shields.io/badge/Express-0f172a?style=flat-square&logo=express&logoColor=white"/> | REST APIs, middleware, GET / POST / PUT / DELETE |
| **Database** | <img src="https://img.shields.io/badge/MongoDB-0f172a?style=flat-square&logo=mongodb&logoColor=47A248"/> <img src="https://img.shields.io/badge/Mongoose-0f172a?style=flat-square&logo=mongoose&logoColor=880000"/> | Schemas, models, CRUD |
| **Auth** | <img src="https://img.shields.io/badge/JWT-0f172a?style=flat-square&logo=jsonwebtokens&logoColor=d63aff"/> <img src="https://img.shields.io/badge/Firebase-0f172a?style=flat-square&logo=firebase&logoColor=FFCA28"/> <img src="https://img.shields.io/badge/bcrypt-0f172a?style=flat-square"/> | Password hashing, token verification, Google sign-in |
| **Tools** | <img src="https://img.shields.io/badge/Git-0f172a?style=flat-square&logo=git&logoColor=F05032"/> <img src="https://img.shields.io/badge/GitHub-0f172a?style=flat-square&logo=github&logoColor=white"/> <img src="https://img.shields.io/badge/Postman-0f172a?style=flat-square&logo=postman&logoColor=FF6C37"/> <img src="https://img.shields.io/badge/Axios-0f172a?style=flat-square&logo=axios&logoColor=5A29E4"/> | Multer uploads, AsyncStorage, Expo push notifications |

<br/>

## ◆ Architecture

Two mobile clients, one REST API and one database.

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#0f172a','primaryTextColor':'#e2e8f0','primaryBorderColor':'#475569','lineColor':'#94a3b8','clusterBkg':'#0b1020','clusterBorder':'#334155','fontFamily':'Inter, Segoe UI, sans-serif'}}}%%
flowchart LR
    subgraph M["Mobile clients · React Native + Expo"]
        direction TB
        C["<b>CandyApp</b><br/>Customer app"]
        A["<b>CandyAdminJS</b><br/>Admin app"]
    end

    subgraph S["auth-api · Node.js + Express"]
        direction TB
        S1["Authentication<br/>JWT · bcrypt · Firebase verify"]
        S2["Authorization<br/>customer · admin · superadmin"]
        S3["Business logic<br/>products · stock · orders · uploads"]
        S4["Notifications"]
        S1 --> S2 --> S3 --> S4
    end

    D[("MongoDB<br/>Mongoose")]

    C -- "REST · Axios · JWT" --> S1
    A -- "REST · Axios · JWT" --> S1
    S3 <--> D
    S4 -. "push" .-> C
    S4 -. "push" .-> A

    classDef node fill:#0f172a,stroke:#475569,color:#e2e8f0
    classDef accent fill:#111a3a,stroke:#818cf8,color:#e0e7ff
    class C,A node
    class S1,S2,S3,S4 accent
    class D node
```

<br/>

### Order lifecycle

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#0f172a','primaryTextColor':'#e2e8f0','primaryBorderColor':'#475569','lineColor':'#94a3b8','actorBkg':'#0f172a','actorBorder':'#818cf8','actorTextColor':'#e2e8f0','signalColor':'#94a3b8','signalTextColor':'#e2e8f0','fontFamily':'Inter, Segoe UI, sans-serif'}}}%%
sequenceDiagram
    autonumber
    actor U as Customer
    participant App as CandyApp
    participant API as auth-api
    participant DB as MongoDB
    participant Admin as CandyAdminJS

    U->>App: Sign in (email or Google)
    App->>API: Credentials or Firebase token
    API->>API: Verify and issue JWT
    API-->>App: Session token (saved in AsyncStorage)

    U->>App: Place order (Cash on Delivery)
    App->>API: Create order with JWT
    API->>DB: Validate product and stock
    DB-->>API: Stock available
    API->>DB: Save order
    API-->>Admin: New order notification
    API-->>App: Order confirmed

    Admin->>API: Update order status
    API->>DB: Save status
    API-->>App: Status notification
    App-->>U: Updated order tracking
```

<br/>

## ◆ Projects

<table>
<tr>
<td width="33%" valign="top">

#### CandyApp
<sub>CUSTOMER MOBILE APP</sub>

Everything a customer needs, from sign-up to delivery tracking.

- Registration, login and **Google sign-in**
- Product browsing and **categories**
- Shopping **cart**
- **Cash on Delivery** checkout
- Order history and **tracking**
- API-connected **notifications**
- Session persisted with AsyncStorage

<sub>React Native · Expo · Axios · AsyncStorage</sub>

**[View repository →](https://github.com/piyush22uk-cyber/CandyApp)**

</td>
<td width="33%" valign="top">

#### CandyAdminJS
<sub>ADMIN MOBILE APP</sub>

A control panel for running the store from a phone.

- **Product** management
- **Order** management
- Customer viewing
- **Order-status** updates
- Notifications
- **Admin and superadmin** roles
- **Screen-level permissions**

<sub>React Native · React Navigation · REST API</sub>

**[View repository →](https://github.com/piyush22uk-cyber/CandyAdminJS)**

</td>
<td width="33%" valign="top">

#### auth-api
<sub>E-COMMERCE BACKEND</sub>

The REST API that both apps depend on.

- Registration and login
- **JWT** authentication
- **Role-based** authorization
- **Firebase** token verification
- Product and **stock validation**
- Order workflows
- Image uploads with **Multer**
- Customer and admin notifications

<sub>Node.js · Express · MongoDB · Mongoose</sub>

**[View repository →](https://github.com/piyush22uk-cyber/candyapp-customer-backend)**

</td>
</tr>
</table>

<br/>

## ◆ Engineering decisions

| Concern | How I handled it |
|:---|:---|
| **Who is this user?** | Password login with bcrypt hashing and JWT sessions, plus Google sign-in where the Firebase token is verified on the server. |
| **What may they do?** | Role-based authorization in the API for customer, admin and superadmin, mirrored by screen permissions in the admin app. |
| **Is the order valid?** | The API checks the product and available stock before an order is created, so the client is never the source of truth. |
| **How do users stay informed?** | Notifications for both customers and admins when orders are placed or their status changes. |
| **How do files get in?** | Product images are uploaded through Multer on the backend. |
| **How does the app stay signed in?** | The session token is stored on the device with AsyncStorage and attached to API calls through Axios. |

<br/>

## ◆ Education

| Qualification | Institution | Result |
|:---|:---|---:|
| **Bachelor of Computer Applications (BCA)**, 2026 | University College, Chunni Kalan | **69.58%** · 2783 / 4000 |
| **Class 12**, Senior Secondary | Lala Lajpat Rai Senior Secondary School · PSEB | 65.40% · 327 / 500 |
| **Class 10**, Matriculation | Lala Lajpat Rai Senior Secondary School | 85.85% · 558 / 650 |

<sub>Final BCA degree certificate awaited.</sub>

<br/>

## ◆ Contact

I am open to **junior mobile developer** opportunities and happy to walk through any of my projects, the code or the architecture.

| | |
|:---|:---|
| **Email** | [piyush22uk@gmail.com](mailto:piyush22uk@gmail.com) |
| **LinkedIn** | [linkedin.com/in/pardeep-kumar-66aa67434](https://www.linkedin.com/in/pardeep-kumar-66aa67434) |
| **GitHub** | [github.com/piyush22uk-cyber](https://github.com/piyush22uk-cyber) |

<img src="https://capsule-render.vercel.app/api?type=rect&color=0b1020&height=80&section=footer" width="100%" alt=""/>
