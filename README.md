# Hands-On Distributed Systems: Building TicketFlow

**Ten thousand buyers, five hundred seats, one second. Where does your server break?**

Sixty lessons, one system you write yourself. **TicketFlow** sells concert tickets, so every wrong answer is visible: a seat sold twice, a charge with no ticket behind it. You cause each failure, then fix it.

[![full course: 60 lessons](https://img.shields.io/badge/full_course-60_lessons-D92B21?style=flat-square)](https://javatsc.substack.com/p/hands-on-distributed-systems-building?utm_source=github&utm_medium=readme&utm_campaign=ticketflow-java) [![Substack: Hands-on System Design with Java Spring Boot](https://img.shields.io/badge/Substack-Hands--on_System_Design_with_Java_Spring_Boot-FF6719?style=flat-square)](https://javatsc.substack.com/?utm_source=github&utm_medium=readme&utm_campaign=ticketflow-java)

### [Start with Lesson 1 →](https://javatsc.substack.com/p/lesson-1-why-one-server-isnt-enough?utm_source=github&utm_medium=readme&utm_campaign=ticketflow-java)

**Who it is for:** Java developers who have read about locks and queues and want to watch them fail, then fix them.

## Start with the first 3 lessons

Free to read on Substack.

| | Lesson | Code |
|---|---|---|
| **Lesson 1** | [Why One Server Isn't Enough](https://javatsc.substack.com/p/lesson-1-why-one-server-isnt-enough?utm_source=github&utm_medium=readme&utm_campaign=ticketflow-java) | [`ticketflow-lesson-1/`](ticketflow-lesson-1) |
| **Lesson 2** | [A Seat, a Hold, and a Deadline](https://javatsc.substack.com/p/lesson-2-a-seat-a-hold-and-a-deadline?utm_source=github&utm_medium=readme&utm_campaign=ticketflow-java) | [`ticketflow-lesson-2/`](ticketflow-lesson-2) |
| **Lesson 3** | [The Network Is Not Your Friend](https://javatsc.substack.com/p/lesson-3-the-network-is-not-your?utm_source=github&utm_medium=readme&utm_campaign=ticketflow-java) | [`ticketflow-lesson-3/`](ticketflow-lesson-3) |

## Run it now

You need: Java 25 and Maven (Spring Boot 4), or Docker.

```bash
git clone https://github.com/sysdr/ticketflow-java.git
cd ticketflow-java/ticketflow-lesson-1
bash build.sh
bash run.sh         # dashboard: http://localhost:8081

# in a second terminal, same folder
bash stampede.sh    # sends 10,000 buyers
```

## Get the full course

**After the first 3 lessons:** Latency budgets, vertical and horizontal scaling, load balancing, double booking and the fixes that stop it.

### [Subscribe to Hands-on System Design with Java Spring Boot on Substack →](https://javatsc.substack.com/subscribe?utm_source=github&utm_medium=readme&utm_campaign=ticketflow-java)

Want the whole plan first? [Read the curriculum](https://javatsc.substack.com/p/hands-on-distributed-systems-building?utm_source=github&utm_medium=readme&utm_campaign=ticketflow-java).

---

By [SystemDR](https://systemdrd.com/?utm_source=github&utm_medium=readme&utm_campaign=ticketflow-java): hands-on courses in system design, distributed systems and AI engineering. You build the system, run it and break it. [All courses](https://systemdrd.com/courses/?utm_source=github&utm_medium=readme&utm_campaign=ticketflow-java) · [Free lessons](https://systemdrd.com/trial-lessons/?utm_source=github&utm_medium=readme&utm_campaign=ticketflow-java)
