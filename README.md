# Quizora – Online Examination Platform

Quizora is a backend application built with **Java and Spring Boot** that enables teachers to create and manage online MCQ examinations and allows students to attend quizzes using an exam or quiz identifier.

The platform handles quiz creation, question generation, student attempts, answer submissions, and automatic score calculation.

## Features

### 1. Exam Management
- Create and manage examinations.
- Associate questions with specific exams.
- Retrieve exam details using an exam code.

### 2. Question Management
- Create, update, and retrieve MCQ questions.
- Support four options per question.
- Store the correct answer for evaluation.
- Associate questions with their respective exams.

### 3. Quiz Management
- Create quizzes associated with existing exams.
- Configure the number of questions.
- Set quiz duration and passing marks.
- Generate questions based on the configured quiz settings.

### 4. Student Management
- Register and manage student information.
- Identify students using unique roll numbers.
- Associate students with their quiz attempts.

### 5. Quiz Attempt Management
- Allow students to start quizzes.
- Track quiz start and submission timestamps.
- Maintain attempt statuses:
  - `IN_PROGRESS`
  - `SUBMITTED`
  - `TIMED_OUT`
- Prevent duplicate attempts and resubmissions according to the configured validation rules.

### 6. Answer Submission and Evaluation
- Accept student answers through REST APIs.
- Validate submitted question IDs.
- Prevent duplicate question submissions.
- Validate selected options against the available choices.
- Support unanswered questions.
- Calculate scores automatically by comparing submitted answers with the correct answers.
- Persist submitted answers and final scores.
- Use transactional processing to maintain data consistency.
- We can also export the submissions as pdf
## Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Java 17 |
| Backend Framework | Spring Boot |
| Persistence | Spring Data JPA, Hibernate |
| Database | PostgreSQL |
| Build Tool | Maven |
| API Development | REST APIs |
| API Testing | Postman |
| Developer Tools | IntelliJ IDEA, Git, GitHub |
| Libraries | Lombok |

## Application Architecture

Quizora follows a layered architecture to separate API handling, business logic, and database operations.

```text
                 Client / Postman
                        |
                        v
                REST Controllers
                        |
                        v
                  Service Layer
                        |
              +---------+---------+
              |                   |
              v                   v
        Business Logic       Validation
              |
              v
          Repository Layer
              |
              v
           PostgreSQL
```

### Main Domain Entities

- **Exam** – Represents an examination.
- **Question** – Stores MCQ questions and their answer options.
- **Quiz** – Defines quiz configuration, duration, question count, and passing marks.
- **Student** – Stores student information.
- **QuizAttempt** – Tracks a student's quiz attempt, score, status, and timestamps.
- **StudentAnswer** – Stores answers submitted by students.

## Quiz Workflow

1. Teacher creates an exam.
2. Teacher adds MCQ questions to the exam.
3. Teacher creates a quiz and configures its duration, question count, and passing marks.
4. Student starts the quiz using the quiz identifier and registered student details.
5. Backend generates the configured questions.
6. Student submits answers through the submission API.
7. Backend validates the submission and calculates the score.
8. Submitted answers and quiz results are persisted in PostgreSQL.

## API Workflow

The following are examples of the implemented quiz-attempt endpoints.

### Start a Quiz

**Endpoint:** `POST /quiz-attempt/start`

Example request:

```json
{
  "rollNumber": "CS2026001",
  "studentName": "Arun Sivaraj",
  "quizId": 5
}
```

### Generate Questions

**Endpoint:** `GET /quiz-attempt/{attemptId}/questions`

Example:

```http
GET /quiz-attempt/3/questions
```

Returns question details and options without exposing the correct answers.

### Submit Answers

**Endpoint:** `POST /quiz-attempt/submit`

Example request:

```json
{
  "attemptId": 3,
  "submittedAnswers": [
    {
      "questionId": 8,
      "selectedAnswer": "O(1)"
    },
    {
      "questionId": 9,
      "selectedAnswer": "Inheritance"
    },
    {
      "questionId": 10,
      "selectedAnswer": "Collection"
    }
  ]
}
```

The backend validates the submission, persists student answers, calculates marks, and updates the quiz attempt status.

## Database Configuration

### Prerequisites

Make sure the following are installed:

- Java 17 or later
- Maven
###dummy line
###Love You Goki. Thanks for your love and care bae.
