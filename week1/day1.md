# Day 1 Learning (DevOps Introduction)

## What is DevOps?

![DevOps_Infinity Symbol](Images/day1_devops_infinity_symbol.png)


DevOps is the concept which bridges the gap between development and operations team, enabling faster, more reliable, and higher-quality software releases through collaboration, automation and continuous feedback to ease SDLC (Software Development Lifecycle).

### Why Devops needed?

- It ships faster software feature with higher productivity and quality.
- It speeds up the SDLC (Software Development Lifecyle) by automating tasks.
- It helps in improving collaboration between development team and operations team. Thus, briding gap between each other.
- It ensures better product quality and faster issue resolution.

---
## Software Development Life Cycle

Software Development Life Cycle (SDLC) is a structured process used by software development teams to plan, design, develop, test, deploy, and maintain software applications.

### Models of SDLC

---

#### Waterfall Model

![Waterfall Model](Images/day1_waterfall_model.png)

   
It is divided into **Six Phases** and is a traditional, sequential software development approach. 

1. Requirement Gathering
2. System Design
3. Implementation
4. Testing
5. Deployment
6. Maintenance

**Problem Statement** : All the requirement needed to be identified and gathered earlier, which made it difficult to accomodate changes or update features to software. Also, Testing happened relatively late. Changes were expensive.

---

#### Agile Model

![Agile_model](Images/day1_agile_model.png)

Agile is sprint-based iterative and incremental approach to software development. Each sprint plans, designs, develops, tests, deploys, and reviews one feature before moving to another sprint.

For instance, developing e-commerce application:
- Sprint 1: User Registration, and login
- Sprint 2: Product listing
- Sprint 3: Shopping Cart
- Sprint 4: Payment Integration
- Sprint 5: Testing and improvements

**Advantages**: It is flexible to changing requirement, gives continuous feedback to developer, with faster quality deliver of usable feaures, and encourages teamwork. 

**Disadvantages**: Needs continous collaboration where DevOps is needed for continuous integration and continuous development.

---

#### Other Model of SDLC

There are other model of SDLC such as **V-Model** which is an extension of Waterfall model, **Spiral Model**, **Prototype Model**, **RAD Model**. The Model of SDLC is adopted as per the requirement of the project.

1. **V-Model (Verification and Validation Model):** Its main idea is that every development phase has a corresponding testing phase.

![v-shaped](Images/day1_v-shaped.png)

2. **Spiral Model:** The Spiral Model combines iterative development with risk analysis.

![spiral_model](Images/day1_spiral_model.png)

3. **Prototype Model:** The Prototype Model involves building an early working version of software before developing the complete application.

![prototype_model](Images/day1_prototype_model.png)

4. **RAD Model (Rapid Application Development):** RAD focuses on developing software quickly through rapid prototyping, reusable components, and continuous user feedback.

![RAD](Images/day1_RAD_model.png)

5. **Big Bang Model:** The Big Bang Model is an informal development approach where developers start building software with minimal planning and requirements.

![big_bang_model](Images/day1_big_bang_model.png)


---

**DevOps** is a Concept mainly used with **Agile Model** of **SDLC**.

---

## DevOps Lifecycle and tools

### DevOps Core IT Principle

1. **Collaboration**: Developers and IT teams work together
2. **Automation**: Tasks like testing and deployement are automated.
3. **Continuous Improvement**: Regularly enhance and optimized processes.

### Role of DevOps Engineer

1. Bridges the gap between Development and Operations team.
2. Ensures CI/CD pipelines are set up and working efficiently.
3. Manages infrastructure, automation, and monitoring.
4. Enhances system reliability, scalability and performance.

### Required DevOps tools and skills

1. Programming Languages like Python, Go, and JS as per the tech stack involved in SDLC.
2. Linux Fundamentals and Operation system concepts with Bash/Shell scripting.
3. Strong Networking Fundamentals.
4. Version control like Git, and Version Control Hosting Platform like Github, and Gitlab.
5. Containerization Fundamentals including Docker, and Container Orchestration using Kubernetes.
6. Cloud Platform like AWS, Azure, and GCP.
7. Usage with Infrastructure provisioning tools like Terraform, Configuration Management tools like Ansible.
8. Should know Logs scraping, monitoring and visualization tools like Graphana, and Prometheus.
9. Should have Problem solving approach, and know additional tools.
10. Github Actions, QA Testing fundamental tools, and certain level of concept regarding system design.

The main job of **DevOps** is to **create and maintain pipeline for automating task during SDLC** while also handling errors and notifying developers of feedback.




---

## Day 1 Task

1. Install **Oracle VirtualBox** from [Official Oracle Website](https://www.virtualbox.org/wiki/Downloads), and install it in your host os.

![Virtual_box_already_installed](Images/day1_work_virtualbox.png)

2. Download Ubuntu 20.04 Server ISO from [releases.ubuntu.com/20.04](https://releases.ubuntu.com/20.04/)

![Downloaded Image](Images/day1_ubuntu_20.png)