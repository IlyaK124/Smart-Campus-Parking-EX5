# Smart Campus Parking - Exercise 5 Submission

## Team Details

- **Student 1:** Ilya kaganovski | 320533490
- **Student 2:** Oriyan Eliguev | 325424166
- **Course:** 61756 - Software Engineering Methods, Braude College of Engineering, Karmiel

## 3-Layer System Architecture

- **Layer 1 (`ocsf.*`) + Layer 2 (`braude-ocsf-plus`):** Standalone reusable communication framework (untouched). Provides `EnhancedServer` (Command Dispatcher), `ClientSessionManager` (Unicast / Group Push / Broadcast + automatic disconnect cleanup), `EnhancedClient` (`CompletableFuture` + `onPush`), and `MessageEnvelope` (compile-time `Serializable` enforcement).

- **Layer 3 (`parking-common`):** Pure immutable `Serializable` DTO records (`ParkingSpotDTO`, `ReserveSpotRequest`, `ReleaseSpotRequest`) and `MessageType`.

- **Layer 3 (`parking-server` + MySQL 8.0):** `SmartCampusServer` + `JdbcParkingSpotRepository` implementing `ParkingSpotRepository` (Dependency Inversion Principle) with atomic Optimistic Locking (`WHERE version = ?`).

- **Layer 3 (`parking-client`):** `ParkingClientService` + `ConsoleClientApp` (zero MySQL dependency).

## Build & Run Instructions

1. Execute `sql/schema.sql` on MySQL 8.0+ (port `3306`) to initialize `smart_campus_parking.parking_spots`.

2. Open the root `pom.xml` in IntelliJ IDEA Ultimate (BellSoft Liberica Full JDK 25) and reload all Maven modules.

3. Configure the `DB_PASSWORD` environment variable with your local MySQL password. Restart IntelliJ after setting the environment variable.

4. Run the JUnit 5 test suites:
   - `OcsfPlusFrameworkTest`
   - `ParkingServerIntegrationTest`
   - `ParkingClientServiceTest`

5. Live demo (`Run -> Run...`):
   - Start `1. SmartCampusServer (Port 5555)`.
   - Start `2. ConsoleClient - Student 1`.
   - Start `3. ConsoleClient - Student 2`.

## Concurrency & AI Verification Summary

- **Concurrency Fix (`TODO 4`):** Replaced the vulnerable `Check-Then-Act` sequence with a single atomic conditional `UPDATE` using the parking spot status and version number. The solution uses MySQL InnoDB row-level locking and was verified against 10 concurrent clients in `test04`. Only one client successfully reserved the parking spot, while the other nine received a CONFLICT response.

- **AI Workflows:** We used AI to identify the concurrency issue in the original `reserveSpot()` method and suggest an Optimistic Locking solution. We also used AI to generate the negative authorization test `test05_unauthorizedStudentCannotReleaseOthersSpot`. Both solutions were verified by running the JUnit 5 integration tests.

## Verification Checklist

- [x] `OcsfPlusFrameworkTest` (`braude-ocsf-plus`) - PASSED
- [x] `ParkingServerIntegrationTest` (`test01`..`test05`, including AI-generated authorization test) - PASSED (5/5)
- [x] `ParkingClientServiceTest` (`parking-client`, no MySQL) - PASSED
