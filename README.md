# Minimal Bug Reproduction: Spring Modulith Native Image Flyway Scoping Issue

This repository contains a minimal, self-contained reproduction codebase demonstrating an issue where **Spring
Modulith's module-scoped Flyway migrations fail to resolve correctly when compiled as a GraalVM Native Image**.

## The Problem

* **On the standard JVM (`./gradlew bootRun`):** Spring Modulith hooks into Flyway automatically, routing the `order`
  module's migrations to `db/migration/order/`. The application boots and migrates successfully.
* **As a GraalVM Native Image (`./gradlew nativeCompile`):** The compiled binary fails at startup because Flyway drops
  the dynamic module routing scope and attempts to find migrations directly in the root directory
  `db/migration/V1__init_orders.sql` instead of the module-scoped `db/migration/order/` directory.

---

## Environment

* **Java/GraalVM Vendor:** Oracle GraalVM 25.0.3 (Java 25)
* **Frameworks:** Spring Boot 4.1.0, Spring Modulith 2.1.0
* **Database:** H2 (In-Memory, no external configuration or setup needed)

---

## Steps to Reproduce

### Step 1: Build the Native Image

Ensure your local environment is running Oracle GraalVM 25.0.3 and execute:

```bash
./gradlew nativeCompile

```

### Step 2: Run the Native Binary

Execute the compiled binary:

```bash
./build/native/nativeCompile/modulith-flyway-native

```

### Step 3: Observe the Exception

The binary will fail on startup, throwing an exception showing that Flyway cannot locate or route the module-scoped
resource path within the native image execution context.

---

## Project Structure

* `src/main/java/io/github/rivon0507/modulithflywaynative`: Minimal Spring Boot application layout.
* `src/main/resources/db/migration/order/V1__init_orders.sql`: Module-scoped migration file which becomes
  unreachable/misrouted natively.

```