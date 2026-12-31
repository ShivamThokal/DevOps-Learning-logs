# SDLC, DevOps, APIs, and Git

## 1. Software Development Life Cycle (SDLC)

**SDLC (Software Development Life Cycle)** is a structured process used to plan, design, develop, test, deploy, and maintain software.

It helps teams deliver software in a systematic way while managing quality, cost, time, and project requirements.

### Common SDLC phases

1. **Requirement analysis:** Understand what the customer or user needs.
2. **Planning:** Estimate time, cost, resources, and project risks.
3. **Design:** Plan the software architecture, database, UI, and system components.
4. **Development:** Write the code and build the application.
5. **Testing:** Check the application for bugs and verify that requirements are met.
6. **Deployment:** Release the application to users or the production environment.
7. **Maintenance:** Fix issues, improve performance, and add or update features after release.

> Different SDLC models organize and repeat these phases differently.

## 2. Waterfall Model

The **Waterfall Model** is a traditional, sequential SDLC model. Work generally moves from one phase to the next in order.

### Flow

```text
Requirement Analysis
        |
        v
      Design
        |
        v
    Development
        |
        v
      Testing
        |
        v
    Deployment
        |
        v
    Maintenance
```

### How it works

- Requirements are gathered and documented first.
- The design is prepared based on those requirements.
- Developers implement the design.
- The completed software is tested.
- The software is deployed and then maintained.

In the traditional Waterfall approach, a phase is generally completed and reviewed before the next phase begins. Going back to an earlier phase can be difficult and costly.

### Advantages

1. Simple and easy to understand.
2. Clear phases, milestones, and documentation.
3. Easier to estimate timelines when requirements are stable.
4. Works well for projects with fixed and well-understood requirements.

### Disadvantages

1. Changes can be difficult and expensive after a phase is completed.
2. Working software is usually delivered late in the process.
3. Testing happens relatively late.
4. It is less suitable when requirements frequently change.

### Example

A project with fixed requirements, such as a small system built to a detailed contract or specification, may use a Waterfall-style process.

## 3. Agile Model

**Agile** is an iterative and incremental approach to software development. Instead of building the entire product in one long sequence, the team develops and delivers it in smaller parts, receives feedback, and improves it in repeated cycles.

These cycles are commonly called **iterations** or **sprints**. In Scrum, a sprint is a time-boxed period, often one to four weeks.

### Simplified Agile cycle

```text
        Plan / Requirements
                 |
                 v
               Design
                 |
                 v
             Development
                 |
                 v
               Testing
                 |
                 v
        Review / Deployment
                 |
                 v
              Feedback
                 |
                 +------> Next iteration
```

### How it works

1. The team selects a small set of requirements or user stories.
2. The team designs and develops those features.
3. The features are tested.
4. The team reviews the result and gathers feedback.
5. The team improves the product in the next iteration.

> Agile is not simply a circular process in which every phase must be repeated in exactly the same way. It is a set of principles and practices that encourage iterative delivery, collaboration, feedback, and adapting to change.

### Advantages

1. Accommodates changing requirements.
2. Delivers useful software in smaller increments.
3. Encourages regular customer and stakeholder feedback.
4. Bugs and issues can be identified earlier.
5. Promotes collaboration and continuous improvement.

### Disadvantages

1. Requires regular communication and active stakeholder involvement.
2. Final cost and delivery date can be harder to predict when scope changes.
3. Poor planning can lead to scope creep.
4. Requires disciplined teams and effective prioritization.

### Example

For an e-commerce application:
- Sprint 1: User registration and login.
- Sprint 2: Product listing and search.
- Sprint 3: Shopping cart.
- Sprint 4: Payment integration.

Each increment is tested and reviewed before or as the next increment is developed.

## 4. Lean Software Development

**Lean Software Development** is an approach inspired by Lean manufacturing. Its goal is to deliver value to the customer while reducing waste, improving flow, and continuously improving the development process.

### Seven Lean principles

1. **Eliminate waste:** Remove activities that do not add value, such as unnecessary waiting, rework, or unused features.
2. **Build quality in:** Prevent defects through good engineering practices, reviews, and automated testing.
3. **Create knowledge:** Learn through experiments, feedback, and sharing information.
4. **Defer commitment:** Keep options open and make important decisions when enough information is available.
5. **Deliver fast:** Deliver useful work quickly to get feedback.
6. **Respect people:** Trust the team, encourage collaboration, and support people in solving problems.
7. **Optimize the whole:** Improve the complete delivery process rather than optimizing only one team or phase.

### Example

Suppose a team is developing a mobile application. Instead of building ten features that users may not need, the team first delivers the most valuable features, gathers feedback, and prioritizes the next improvements.

### Advantages

- Reduces unnecessary work and delays.
- Improves delivery speed and quality.
- Encourages continuous learning.
- Focuses on customer value.

### Disadvantages

- Requires teams to identify waste correctly.
- Needs strong communication and continuous improvement.
- Overemphasis on speed or cost reduction can harm quality if applied poorly.

## 5. Waterfall vs. Agile vs. Lean

| Feature | Waterfall | Agile | Lean |
|---|---|---|---|
| Main focus | Sequential phases | Iterative delivery and feedback | Customer value and waste reduction |
| Requirements | Usually defined early | Can evolve | Prioritized by value |
| Delivery | Usually later, after major phases | Frequent increments | Fast flow of value |
| Handling changes | More difficult | More flexible | Encourages decisions based on learning |
| Feedback | Often at phase reviews | Frequent | Continuous improvement |
| Best suited to | Stable requirements | Changing requirements | Improving efficiency and value |

## 6. DevOps

**DevOps** is a culture, set of practices, and collection of tools that bring software development (Dev) and IT operations (Ops) teams closer together.

Its goal is to deliver software faster and more reliably through collaboration, automation, continuous integration, continuous delivery/deployment, monitoring, and feedback.

> DevOps does not only bridge the development and testing teams. It connects development, testing, operations, security, and other stakeholders across the software delivery lifecycle.

### DevOps lifecycle

```text
Plan -> Code -> Build -> Test -> Release
  ^                                  |
  |                                  v
Monitor <- Operate <- Deploy <-------+
```

This is a simplified continuous loop. Teams use feedback from production monitoring and operations to plan future improvements.

### What will we learn? — DevOps tools

| Tool | Purpose | Explanation |
|---|---|---|
| Git | Version control | Tracks changes in source code and supports collaboration |
| GitHub | Code hosting and collaboration | Hosts Git repositories and supports pull requests, issues, and workflows |
| Docker | Containerization | Packages an application and its dependencies into containers |
| Kubernetes | Container orchestration | Deploys, scales, and manages containerized applications |
| Terraform | Infrastructure as Code (IaC) | Defines and provisions infrastructure using configuration files |
| Jenkins | CI/CD automation | Automates build, test, and delivery pipelines |
| Maven | Java build tool | Manages dependencies and builds Java projects |
| SonarQube | Code quality and static analysis | Detects code-quality issues and potential bugs and security hotspots |
| Datadog | Monitoring and observability | Monitors infrastructure, applications, logs, and performance |

**Important clarification:** SonarQube is not a replacement for all software testing. It performs static code analysis and helps identify code-quality and security issues. Functional and other tests are still needed.

### CI/CD

- **CI (Continuous Integration):** Developers frequently merge code changes into a shared repository. Automated builds and tests help detect problems early.
- **CD (Continuous Delivery):** Code changes are automatically prepared for release, but production release may require approval.
- **Continuous Deployment:** Every change that passes the pipeline's required checks is automatically deployed to production.

## 7. What is an API?

**API (Application Programming Interface)** is a defined interface that allows two software components or systems to communicate and exchange data or request services.

For example:
- A weather application sends a request to a weather API.
- The API processes the request or retrieves the required data.
- It returns a response, often in JSON format.
- The application displays the weather information to the user.

### Basic API communication

```text
Client / Application
        |
        | Request
        v
      API
        |
        v
  Backend / Service
        |
        | Response
        v
Client / Application
```

### Common API styles and mechanisms

The following are commonly discussed API types, although they are not all the same kind of category.

#### 1. REST API (Representational State Transfer)

- An architectural style commonly used to build web APIs.
- Commonly uses HTTP methods such as GET, POST, PUT, PATCH, and DELETE.
- Often exchanges data in JSON format.
- Resources are identified using URLs.

Example:

```http
GET https://api.example.com/users/10
```

This requests information about user 10.

Common HTTP methods:

| Method | Purpose |
|---|---|
| GET | Retrieve data |
| POST | Create a resource or submit data |
| PUT | Replace a resource |
| PATCH | Partially update a resource |
| DELETE | Delete a resource |

#### 2. GraphQL

- An API query language and runtime.
- Clients specify the data they need.
- Often uses a single endpoint.
- Can reduce the need for multiple requests when related data is required.

Example query:

```graphql
{
  user(id: 10) {
    name
    email
  }
}
```

#### 3. SOAP (Simple Object Access Protocol)

- A messaging protocol for exchanging structured information.
- Uses XML-based messages.
- Often used in enterprise systems and integrations that require formal contracts and established standards.

#### 4. gRPC (gRPC Remote Procedure Calls)

- A high-performance remote procedure call framework.
- Commonly uses Protocol Buffers (protobuf) for message serialization.
- Often uses HTTP/2.
- Useful for communication between services.

#### 5. WebSocket

- A communication protocol that provides a persistent, two-way connection between client and server.
- Useful when both sides need to send data with low delay.
- Common use cases include chat applications, live notifications, and real-time dashboards.

#### 6. Webhooks

- A mechanism where one system sends an HTTP request to another system when a particular event occurs.
- Instead of repeatedly asking whether something happened (polling), the receiving system gets notified when the event occurs.

Example: A payment provider sends a webhook to your backend after a payment succeeds.

### Quick comparison

| API style / mechanism | Communication pattern | Common use |
|---|---|---|
| REST | Request-response over HTTP | Web and mobile backends |
| GraphQL | Client-defined queries | Fetching related data |
| SOAP | Structured XML messaging | Enterprise integrations |
| gRPC | Remote procedure calls | Service-to-service communication |
| WebSocket | Persistent two-way communication | Chat and live updates |
| Webhooks | Event-triggered HTTP requests | Payment and event notifications |

## 8. What is Git?

**Git is a free, open-source, distributed version control system (DVCS) that tracks changes in files over time.**

It helps developers:
- Track the history of code changes.
- Restore earlier versions when necessary.
- Work on separate features using branches.
- Merge work from multiple developers.
- Collaborate without manually exchanging code files.

### What do these terms mean?

- **Free:** Git can be used without paying a license fee.
- **Open source:** Its source code is publicly available, and it is developed under an open-source license.
- **Version control system:** It records changes to files so that earlier versions and the history of a project can be reviewed.
- **Distributed:** Each developer can have a complete local copy of the Git repository, including its history. Developers can commit locally and exchange changes with remote repositories.

### Git vs. GitHub

| Git | GitHub |
|---|---|
| A version control tool | A hosting and collaboration platform |
| Installed and used locally or in other environments | Commonly accessed through a website, desktop app, or Git integrations |
| Tracks file changes and history | Hosts Git repositories and adds collaboration features |
| Works without GitHub | Uses Git repositories |

**Remember:** Git and GitHub are not the same thing. Git is the version control system; GitHub is one platform for hosting and collaborating on Git repositories.

### Basic Git workflow

```text
Working Directory
       |
       | git add
       v
Staging Area
       |
       | git commit
       v
Local Repository
       |
       | git push
       v
Remote Repository (e.g. GitHub)
```

### Common Git commands

| Command | Purpose |
|---|---|
| `git init` | Initialize a Git repository |
| `git clone <url>` | Copy a remote repository to your machine |
| `git status` | Show the current state of files |
| `git add .` | Stage changes |
| `git commit -m "message"` | Save staged changes in local history |
| `git log` | View commit history |
| `git branch` | List branches |
| `git switch -c feature-name` | Create and switch to a new branch |
| `git switch main` | Switch to the main branch |
| `git merge feature-name` | Merge a branch into the current branch |
| `git pull` | Fetch and integrate remote changes |
| `git push` | Send local commits to a remote repository |

## 9. Quick Revision

- **SDLC:** Process followed to build and maintain software.
- **Waterfall:** Sequential development model.
- **Agile:** Iterative development with frequent feedback.
- **Lean:** Focuses on customer value and eliminating waste.
- **DevOps:** Collaboration and automation across development and operations.
- **CI:** Frequently integrate code and run automated checks.
- **CD:** Automate the path from code changes to release.
- **API:** Interface that allows software systems to communicate.
- **REST:** HTTP-oriented API architectural style.
- **GraphQL:** Query language for APIs.
- **SOAP:** XML-based messaging protocol.
- **gRPC:** Remote procedure call framework.
- **WebSocket:** Persistent two-way communication protocol.
- **Webhook:** Event-triggered notification sent to another system.
- **Git:** Distributed version control system.
- **GitHub:** Platform for hosting and collaborating on Git repositories.

## 10.  Interview Questions

1. What is SDLC, and what are its phases?
2. Explain the Waterfall model with its advantages and disadvantages.
3. What is Agile? What is a sprint?
4. Explain the difference between Waterfall and Agile.
5. What is Lean Software Development? Explain its seven principles.
6. What is DevOps, and why is it needed?
7. Explain the purpose of Git, Docker, Kubernetes, Terraform, and Jenkins.
8. What is the difference between Continuous Delivery and Continuous Deployment?
9. What is an API? Give a real-world example.
10. Explain REST, GraphQL, SOAP, and gRPC.
11. What is the difference between WebSockets and Webhooks?
12. What is Git, and why is it called distributed?
13. What is the difference between Git and GitHub?
14. Explain the Git working directory, staging area, and repository.
15. What is the difference between `git pull` and `git push`?

---
**Dated:** 30 December 2026