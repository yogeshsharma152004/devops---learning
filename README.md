# My DevOps Learning Journey 🚀

Documenting my transition from Full Stack Development into DevOps Engineering — learning in public, one day at a time.

---

## 📌 Progress Tracker

- [x] Day 1: What is DevOps? Why DevOps?
- [x] Day 2: SDLC (Software Development Life Cycle)
- [x] Day 3: Prerequisites for Learning DevOps
- [x] Day 3: Virtual Machines & Virtualization
- [x] Day 4: Creating VMs on AWS (EC2) and Automation

---

## Day 1: What is DevOps? Why DevOps?

**What I learned:**

- DevOps is a culture that organizations adopt to improve application delivery speed
- It's about being able to ship a new version in just 1-2 hours, instead of days
- The 4 pillars of DevOps: **Automation, Quality, Continuous Monitoring, Continuous Testing**
- The end goal: zero manual process in delivery + faster releases

**Key takeaway:**

Before DevOps, releasing one application needed multiple people — developers, system admins, build & release engineers, testers, server admins — making the process slow and manual. DevOps brings structure to eliminate that friction and speed things up.

---

## Day 2: SDLC (Software Development Life Cycle)

**What I learned:**

- SDLC is a standard process followed by software industries to design, develop, and test a product
- End goal: deliver a high-quality product through a structured process
- The 6 phases of SDLC:
  1. **Planning** — gathering requirements and fundamentals
  2. **Defining** — requirements are documented in an SRS (Software Requirements Specification) document
  3. **Designing** — critical phase involving HLD (High Level Design) and LLD (Low Level Design)
  4. **Building** — development of the application
  5. **Testing** — QA team deploys and tests on a server
  6. **Deployment** — application is promoted to production for the customer

**Key takeaway:**

A DevOps engineer's role starts from the Building phase onwards. While Planning, Defining, and Designing happen before, DevOps focuses on Build → Test → Deploy — ensuring none of these steps are manual, and everything runs in an automated way. That's exactly where DevOps speeds up the entire delivery process.

---

## Day 3: Prerequisites for Learning DevOps

**What I learned:**

- A DevOps engineer doesn't interact directly with the customer — requirements pass through multiple roles first
- Flow: Customer → Business Analyst (BRD) → Product Manager (prioritization) → Product Owner (Epics/Features) → Software Architect (HLD/LLD) → Development Team
- DevOps engineers provide infrastructure (Kubernetes clusters, Docker files, Git repos) for developers to build on
- Developer, QE, DBA, and DevOps Engineer work together as one **Scrum team**, following **Sprint** cycles (2-3 weeks)
- Introduced to **Jira** — understood Epics, Stories, and how work is tracked within a sprint

**Key takeaway:**

A DevOps engineer's role goes beyond setup — it also involves identifying gaps in the SDLC to speed up delivery. In the shared example, an org reduced delivery time from 3 months to 2 months through better DevOps practices.

---



## Day 3: Virtual Machines & Virtualization

**What I learned:**
- Efficiency analogy: a 1-acre plot with one house wastes land, while renting out the spare land uses it well
- Problem: a company buys 5 servers for 5 teams, and an app using only 5 GB of a 50 GB server wastes the rest
- **Virtualization**: install a **hypervisor** (software that creates VMs) on one physical server and create as many virtual servers as needed
- A **VM** is a virtual computer with its own virtual CPU, memory, storage and OS
- VMs are separated by **logical isolation** (done by software, not physical separation), so one VM does not depend on another
- DevOps is all about improving efficiency, and virtualization is one way to do it

**Key takeaway:**
Instead of one physical server per app, one server can host many isolated VMs. This uses hardware efficiently and saves cost.

---

## Day 4: Creating VMs on AWS (EC2) and Automation

**What I learned:**
- On AWS or Azure, a VM (EC2 instance) is created by sending a request, and the cloud responds with details such as the IP address
- Manual creation works for 1-2 VMs, but creating 100+ VMs in a day needs automation
- AWS exposes the **EC2 API**, so scripts can create instances instead of using the UI
- Every API request must be **valid**, **authenticated** and **authorized**
- Ways to automate: AWS CLI, AWS API/SDKs, CloudFormation, CDK, and Terraform (works across clouds)

**Key takeaway:**
A DevOps engineer writes scripts so that VMs can be created in any number, at any time, without manual work.


---