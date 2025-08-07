# Microservices-Based School Management System

This is a **microservices-based school management system** designed to demonstrate the architecture, communication, and scalability of distributed systems using Spring Boot.

## 🏗️ Project Structure

The system is broken into independent services, each responsible for a specific domain:

- **Student Service** – Manages student-related operations (create, update, fetch students)
- **School Service** – Manages school-related data and interacts with Student Service
- **API Gateway** – Routes external requests to appropriate services
- **Eureka Server** – Service discovery for microservices

## 🔧 Tech Stack

- **Java 17**
- **Spring Boot**
- **Spring Cloud Netflix Eureka**
- **Spring Cloud Gateway**
- **Lombok**
- **Maven**
- **RESTful APIs**

## 📦 Microservices Overview

| Service         | Port | Description                          |
|----------------|------|--------------------------------------|
| Eureka Server   | 8761 | Service registry for microservices   |
| API Gateway     | 8080 | Entry point to route external calls  |
| Student Service | 8081 | Handles student data and endpoints   |
| School Service  | 8082 | Manages schools and links to students|

## 🔁 Inter-Service Communication

- Uses **RestTemplate** to communicate between School Service and Student Service.
- All services register with **Eureka Server** for discovery.
- **API Gateway** handles routing and centralizes external access.

## ▶️ How to Run

Make sure you have Java and Maven installed.

1. Start **Eureka Server**
   cd eureka-server
   mvn spring-boot:run
2. Start Student Service
  cd student-service
   mvn spring-boot:run
3. Start School Service
  cd school-service
  mvn spring-boot:run
4. Start API Gateway
  cd api-gateway
  mvn spring-boot:run
5. API Endpoints
   Student Service
   GET    /students
   POST   /students
6. School Service
   GET    /schools
   POST   /schools


                                               Developed and maintained by RoshanG28
