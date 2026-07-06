# Jenkins Pipeline Demo

This project demonstrates a basic **Jenkins Declarative Pipeline** using multiple stages to simulate a simple CI/CD workflow.

---

## Overview

The pipeline includes the following stages:

- Checkout
- Build
- Test
- Deploy

It also demonstrates how to use **post-build actions** to handle successful and failed pipeline executions.

---

## Pipeline Workflow

```
GitHub Repository
        │
        ▼
   Checkout Code
        │
        ▼
      Build
        │
        ▼
       Test
        │
        ▼
      Deploy
        │
        ▼
 Success / Failure
```

---

## Pipeline Stages

### Checkout
Clones the source code from the GitHub repository.

### Build
Simulates the application build process.

### Test
Simulates running application tests.

### Deploy
Simulates the deployment stage.

### Post Actions
Displays a success or failure message after pipeline execution.

---

## Technologies

- Jenkins
- Declarative Pipeline
- Git
- GitHub

---

## Learning Objectives

- Create a Jenkins Declarative Pipeline
- Organize workflows into stages
- Integrate GitHub with Jenkins
- Understand post-build actions
- Learn the basic structure of CI/CD pipelines

---

## Author

**Shahd Ahmed**

Junior DevOps & AWS Cloud Engineer

GitHub: https://github.com/shahdahmed123
