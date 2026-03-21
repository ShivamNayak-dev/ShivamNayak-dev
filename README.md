<div align="center">

# 👋 Hey, I'm Shivam Nayak

### Java Backend Engineer · Microservices · Spring Boot · System Design

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=6366F1&center=true&vCenter=true&width=600&lines=Java+Backend+Engineer;Spring+Boot+%7C+Microservices+%7C+Kafka;Building+Production-Grade+Systems;Open+to+Work+%F0%9F%9A%80" alt="Typing SVG" />

<br/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Shivam_Nayak-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/shivam-nayak-886495297/)
[![GitHub](https://img.shields.io/badge/GitHub-ShivamNayak--dev-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ShivamNayak-dev)
[![Email](https://img.shields.io/badge/Email-shivamkumarnayak15@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:shivamkumarnayak15@gmail.com)

</div>

---

## 🧑‍💻 About Me

```java
public class ShivamNayak {

    String role        = "Java Backend Engineer";
    String university  = "Sharda University — B.Tech CSE (2022–2026)";
    String location    = "Greater Noida, India";

    String[] currentlyBuilding = {
        "Production-grade booking systems",
        "Event-driven microservices with Kafka",
        "Graph-based social networks with Neo4j"
    };

    String[] askMeAbout = {
        "Spring Boot", "Microservices", "System Design",
        "Kafka", "Redis", "PostgreSQL", "Neo4j", "Stripe Payments"
    };

    boolean openToWork = true; // ← actively looking for opportunities!
}
```

---

## 🚀 Featured Projects

<table>
<tr>
<td width="50%" valign="top">

### ⚡ [HotelCore]([https://github.com/ShivamNayak-dev/HotelCore](https://github.com/ShivamNayak-dev/hotel-booking-Management-system))
**Concurrent Hotel Booking Engine**

A production-grade hotel booking backend solving real engineering problems — race conditions, dynamic pricing, and fraud-safe payments.

**🔥 Key Engineering:**
- `PESSIMISTIC_WRITE` locking — prevents double booking
- **Decorator Pattern** — 5-layer dynamic pricing pipeline (Surge → Occupancy → Urgency → Holiday)
- **Stripe** webhook-only booking confirmation (fraud-safe)
- `HotelMinPrice` materialized table — search optimization
- Hourly `@Scheduled` batch pricing update job

![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat&logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Stripe](https://img.shields.io/badge/Stripe-635BFF?style=flat&logo=stripe&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=flat&logo=jsonwebtokens&logoColor=white)

</td>
<td width="50%" valign="top">

### 🔗 [ProNet](https://github.com/ShivamNayak-dev/ProNet)
**Scalable Professional Networking Backend**

A full microservices system inspired by LinkedIn — 7 independent services, each owning its own database.

**🔥 Key Engineering:**
- **Neo4j Graph DB** — connections stored as graph edges with Cypher queries
- **JWT at API Gateway** — services never touch auth logic
- **Apache Kafka** — 4 async event topics (posts, likes, connections)
- `ThreadLocal` UserContextHolder — same pattern as Spring Security
- **Feign interceptor** — auto-propagates user context across services
- **Kubernetes-ready** config profiles

![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat&logo=apachekafka&logoColor=white)
![Neo4j](https://img.shields.io/badge/Neo4j-008CC1?style=flat&logo=neo4j&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Eureka](https://img.shields.io/badge/Spring_Cloud-6DB33F?style=flat&logo=spring&logoColor=white)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🎬 [TicketFlow](https://github.com/ShivamNayak-dev/TicketFlow)
**Event Booking & Seat Management Engine**

A full-featured movie ticket booking backend with real-time seat locking, waitlist queues, and email notifications.

**🔥 Key Engineering:**
- **Seat lock expiry scheduler** — releases locks every minute via bulk `UPDATE`
- **Spring Application Events + `@Async`** — notifications never block booking API
- **Redis caching** — `@Cacheable` with 15-min TTL on shows and movies
- **Waitlist system** — position tracking, auto-notify on cancellation
- **Real emails** via JavaMailSender — persisted before sending
- **Analytics APIs** — revenue, occupancy %, peak hours, top movies

![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat&logo=springboot&logoColor=white)
![Stripe](https://img.shields.io/badge/Stripe-635BFF?style=flat&logo=stripe&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)

</td>
<td width="50%" valign="top">

### 🌱 Currently Working On...

- 🔧 Completing Stripe payment integration in TicketFlow
- 📚 Deepening System Design knowledge
- ☁️ AWS deployment for all 3 projects
- 🧪 Adding unit tests with JUnit 5 + Mockito
- 🌐 Building a React frontend for HotelCore

**📖 Research Paper:**
> *"Crowdfunding Application in Health Sector Using Blockchain for Transparency"*
> Presented at academic conference — received presentation certificate.

</td>
</tr>
</table>

---

## 🛠️ Tech Stack

<div align="center">

### Backend
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Apache_Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white)
![Hibernate](https://img.shields.io/badge/Hibernate-59666C?style=for-the-badge&logo=hibernate&logoColor=white)

### Databases & Cache
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Neo4j](https://img.shields.io/badge/Neo4j-008CC1?style=for-the-badge&logo=neo4j&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)

### Cloud & DevOps
![AWS](https://img.shields.io/badge/AWS-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

### Frontend
![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)

</div>

---

## 📊 GitHub Stats

<div align="center">

<img height="180em" src="https://github-readme-stats.vercel.app/api?username=ShivamNayak-dev&show_icons=true&theme=tokyonight&include_all_commits=true&count_private=true"/>
<img height="180em" src="https://github-readme-stats.vercel.app/api/top-langs/?username=ShivamNayak-dev&layout=compact&langs_count=8&theme=tokyonight"/>

</div>

<div align="center">

![GitHub Streak](https://github-readme-streak-stats.herokuapp.com/?user=ShivamNayak-dev&theme=tokyonight)

</div>

---

## 🏆 What Makes Me Different

> Most freshers build **CRUD apps**.
> I build systems that solve **real engineering problems.**

| What I Built | Why It's Hard |
|---|---|
| Pessimistic locking on seat reservation | Prevents race conditions in concurrent bookings |
| Decorator pattern pricing pipeline | 5 chained strategies, Open/Closed Principle |
| Neo4j graph database for connections | Correct data model — connections ARE a graph |
| JWT auth at API Gateway only | Services stay stateless, single responsibility |
| Kafka async notification pipeline | Non-blocking, decoupled, event-driven |
| Seat lock expiry scheduler | Bulk UPDATE every minute — no N+1 queries |

---

## 📫 Let's Connect!

<div align="center">

I'm actively looking for **Java Backend / Full Stack Developer** roles.

If you're hiring or know someone who is — let's talk! 🤝

[![LinkedIn](https://img.shields.io/badge/Connect_on_LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/shivam-nayak-886495297/)
[![Email](https://img.shields.io/badge/Send_Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:shivamkumarnayak15@gmail.com)

</div>

---

<div align="center">

⭐ **If you find my projects interesting, please star them!** ⭐

![Visitor Count](https://komarev.com/ghpvc/?username=ShivamNayak-dev&color=6366f1&style=flat-square&label=Profile+Views)

</div>
