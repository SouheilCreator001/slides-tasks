# TASK 1: TYPES OF REQUIREMENTS
## 10-Minute Presentation

---

## Slide 1: Introduction to Types of Requirements

**What Are Software Requirements?**

A software requirement is a statement of what the software system must do. Requirements are:
- Conditions or capabilities that a user needs to solve a problem
- Conditions for the software system
- A statement of what the system must do
- The foundation for an agreement between customer and development team

**Why Do Requirements Matter?**
Requirements form the basis for all subsequent software development activities.

---

## Slide 2: Levels of Requirements

Software requirements exist at **three distinct levels**:

### Business Requirements
- **What:** The higher-level objectives of the business
- **Who:** Business sponsors, managers
- **Focus:** Why we're building this solution
- **Example:** "Reduce customer order processing time by 50%"

### User Requirements  
- **What:** What users need to accomplish their tasks
- **Who:** End users, customers
- **Focus:** What users must be able to do
- **Example:** "Users must be able to submit orders online"

### Functional Requirements (Software Requirements)
- **What:** What the system does technically
- **Who:** Developers, testers
- **Focus:** Specific system behaviors and capabilities
- **Example:** "The system shall validate the order against inventory before confirming"

---

## Slide 3: Relationships Among Requirement Levels

**Hierarchical Structure:**

```
Business Requirements (Business Vision & Objectives)
          ↓
User Requirements (What users need to accomplish)
          ↓
Functional Requirements (System behaviors & features)
          ↓
Implementation (Code, design, testing)
```

**Document Relationships:**

1. **Vision and Scope Document** - Business requirements
2. **User Requirements Specification** - User-level needs  
3. **Software Requirements Specification (SRS)** - Functional requirements
4. **Design Documents** - Technical implementation

Each level of requirements document is more detailed than the previous one.

**IMAGE TO ADD:** Three-Level Requirements Hierarchy (Wiegers & Beatty, Chapter 1, page 12)

---

## Slide 4: Types of Requirements

### Functional Requirements
- Describe **what the system does**
- System actions, behaviors, and data processing
- Features and capabilities
- Use cases and scenarios
- **Examples:**
  - "The system shall allow users to create new accounts"
  - "The system shall display real-time inventory status"
  - "The system shall generate monthly reports"

### Non-Functional Requirements (Quality Attributes)
- Describe **how well the system performs**
- Performance, security, usability, reliability, availability
- Constraints and limitations
- **Examples:**
  - "The system shall respond within 2 seconds"
  - "The system shall support 10,000 concurrent users"
  - "90% of users must be able to complete a task without assistance"

---

## Slide 5: The Feature Tree Concept

**What is a Feature Tree?**

A hierarchical representation of system features showing:
- Overall system structure
- Major features and sub-features
- Relationships between features
- Scope boundaries

**Structure Example:**

```
Order Management System
├─ User Management
│  ├─ Login/Authentication
│  ├─ User Profile Management
│  └─ Permission Management
├─ Order Processing
│  ├─ Create Order
│  ├─ Update Order
│  └─ Cancel Order
└─ Reporting
   ├─ Sales Reports
   ├─ Inventory Reports
   └─ Performance Reports
```

**Benefits:**
- Shows complete product scope at a glance
- Helps prioritize features
- Communicates scope to stakeholders
- Organizes requirements logically

**IMAGE TO ADD:** Feature Tree Example (Wiegers & Beatty, Chapter 5, page 95, Figure 5-3)

---

## Slide 6: Stakeholder Participation in Elicitation

**Who Are the Stakeholders?**

Different stakeholders have different perspectives:
- **Customers/Business Sponsors** - Business objectives
- **End Users** - Operational needs
- **Product Managers** - Market perspective
- **Project Managers** - Feasibility and resources
- **Developers/Architects** - Technical constraints
- **Testers** - Quality and validation needs
- **Operations/Support Staff** - Production concerns
- **Regulatory Bodies** - Compliance requirements

**How Stakeholders Participate:**

- **Interviews** - One-on-one discussions
- **Workshops** - Facilitated group sessions
- **Focus groups** - User feedback sessions
- **Observations** - Watching users work
- **Document analysis** - Studying existing systems
- **Reviews and validation sessions** - Verifying requirements

---

## Slide 7: Product vs. Project Requirements

**Product Requirements**
- Focus on the **software itself**
- What goes into the delivered system
- Features, capabilities, quality attributes
- User-visible functionality
- Example: "Account holders shall be able to check balances"

**Project Requirements**  
- Focus on **how we build the product**
- Project timeline and schedule
- Budget and resources
- Team composition and roles
- Development methodology
- Risk management approach
- Example: "Project must be completed in 6 months"

**Key Distinction:**
- **Product requirements** = What software does
- **Project requirements** = How we develop the software

---

## Slide 8: Subdisciplines of Requirements Engineering

Requirements Engineering has two main phases:

### Requirements Development
The process of identifying, analyzing, and specifying what the system should do:

1. **Elicitation** - Gathering requirements from stakeholders
2. **Analysis** - Understanding and refining requirements
3. **Specification** - Documenting requirements clearly
4. **Validation** - Ensuring requirements are correct

### Requirements Management
Managing requirements throughout the project lifecycle:

1. **Change Control** - Managing requirement changes
2. **Configuration Management** - Tracking requirement versions
3. **Traceability** - Linking requirements to design and tests
4. **Status Monitoring** - Tracking requirement implementation
5. **Communication** - Keeping stakeholders informed

---

## Slide 9: Working with the Three Levels

**Practical Approach:**

| Level | Document | Focus | Primary Users |
|-------|----------|-------|---|
| Business | Vision & Scope | Why, business benefits | Sponsors, managers |
| User | User Requirements | What users need to do | End users, customers |
| Functional | SRS | How system implements it | Developers, testers |

**Integration:**
- Business requirements drive user requirements
- User requirements drive functional requirements
- Each builds on the previous level
- All three levels necessary for project success

**IMAGE TO ADD:** Requirements Document Relationships (Wiegers & Beatty, Chapter 10, page 183)

---

## Slide 10: Summary & Key Takeaways

**Remember:**
1. Requirements exist at **three levels** - business, user, and functional
2. Each level has specific stakeholders and purposes
3. **Feature trees** help visualize and organize scope
4. **Multiple stakeholders** must participate in elicitation
5. Distinguish between **product and project** requirements
6. Requirements engineering has two phases: **development and management**

**Why This Matters:**
- Clear requirements reduce misunderstandings
- Different stakeholders need different information
- Organized requirements improve project success
- Managing requirements prevents scope creep

**IMAGE TO ADD:** Requirements Development Process Framework (Wiegers & Beatty, Chapter 3, page 45, Figure 3-1)

---

## IMAGES TO EXTRACT FROM TEXTBOOK

| Slide | Image | Source | Figure # |
|-------|-------|--------|----------|
| 3 | Three-Level Requirements Hierarchy | Chapter 1, page 12 | 1-1 |
| 5 | Feature Tree Example | Chapter 5, page 95 | 5-3 |
| 9 | Requirements Document Relationships | Chapter 10, page 183 | - |
| 10 | Requirements Development Process | Chapter 3, page 45 | 3-1 |

**Textbook:** Karl Wiegers and Joy Beatty, "Software Requirements, 3rd Edition," Microsoft Press, 2013.

---
