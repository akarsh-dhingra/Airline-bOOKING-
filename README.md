# Airline Booking · Flight Inventory API

This is the flight search and inventory service for a two-service airline booking backend. It answers three questions for a client or a booking service: which flights serve a route, what does each seat cost, and how many seats can still be reserved? It stores cities, airports, airplanes, flights, and airplane seat layouts in PostgreSQL. The companion [Flight-BookingService](https://github.com/akarsh-dhingra/Flight-BookingService) owns reservations and payment confirmation.

## How a booking uses this service

1. A client searches `GET /api/v1/flights` for a route and party size. Each match includes the airplane and both airports with their cities.
2. The client sends the chosen flight's numeric `id` and requested seat count to the booking service. That service reads `GET /api/v1/flights/:id` to calculate the total from the stored price.
3. Before committing the reservation, the booking service calls `PATCH /api/v1/flights/:id/seats`. This service locks the flight row, checks availability again, decrements `totalSeats`, and commits. Two competing reservations for the last seats are checked in turn.
4. Payment confirmation updates the booking database. Inventory was already reserved in step 3. The booking service can use the same PATCH route to return seats. Its scheduled expiry job currently skips that call.

`Airplane.capacity` describes the aircraft. `Flight.totalSeats` is the **remaining inventory for one departure** and is supplied when creating that flight. The separate `Seats` table describes physical rows, columns, and cabin classes on an airplane. The booking flow reserves a quantity without assigning seat numbers.

## Run locally

Use Node.js 22, npm, and a running PostgreSQL server. The commands below use a PostgreSQL role named `postgres` with permission to create a database. Substitute your local role and password. The walkthrough uses `curl` and `jq`.

```sh
git clone https://github.com/akarsh-dhingra/Airline-bOOKING-.git
cd Airline-bOOKING-
npm install
createdb -h localhost -U postgres airline_inventory_dev
```

Create `src/config/config.json` in the repository root's `src/config` directory. The model loader selects the `development` entry by default. Git ignores this file.

```json
{
  "development": {
    "dialect": "postgres",
    "host": "localhost",
    "port": 5432,
    "username": "postgres",
    "password": "your-local-password",
    "database": "airline_inventory_dev"
  }
}
```

For a **new, empty development database**, initialize the tables from the models. Start the API on port 3000, the address the booking service calls.

```sh
node --input-type=module -e 'import db from "./src/models/index.js"; await db.sequelize.sync(); await db.sequelize.close()'
PORT=3000 node src/index.js
```

You can also put `PORT=3000` in a root `.env` file. The development script `npm run dev` starts the same entry point with nodemon. In another terminal, run `curl -sS http://localhost:3000/api/v1/info`. The response includes `"message":"API is live"`. This endpoint checks the HTTP process only.

**Why use model sync for this walkthrough?** The create-airport migration already creates `cityId`. A later migration attempts to add the same column again. Model sync gives an empty demo database the tables the running code uses and leaves the migration history unrecorded. Use a dedicated demo database. The sample below also avoids the seed scripts: the flight and seat seeders delete existing rows from their respective tables and assume particular airplane IDs. [Migrations](src/migrations) · [Seeders](src/seeders)

## Create a searchable flight

Run these commands once against the empty demo database in the same shell. The airport creation calls use the IDs returned by the city API. Flight creation uses the two **airport codes** and the **numeric airplane ID**.

```sh
API=http://localhost:3000/api/v1
post() { curl -fsS -H 'Content-Type: application/json' --data "$2" "$API/$1"; }

DEL_CITY=$(post cities '{"name":"Delhi"}' | jq -er '.data.id')
BOM_CITY=$(post cities '{"name":"Mumbai"}' | jq -er '.data.id')
post airports "{\"name\":\"Delhi Airport\",\"code\":\"DEL\",\"cityId\":$DEL_CITY}"
post airports "{\"name\":\"Mumbai Airport\",\"code\":\"BOM\",\"cityId\":$BOM_CITY}"
PLANE=$(post airplanes '{"modelNumber":"A320","capacity":180}' | jq -er '.data.id')

FLIGHT=$(post flights "{
  \"flightNumber\":\"DEMO101\",
  \"airplaneId\":$PLANE,
  \"departureAirportId\":\"DEL\",
  \"arrivalAirportId\":\"BOM\",
  \"departureTime\":\"2030-06-01T08:00:00Z\",
  \"arrivalTime\":\"2030-06-01T10:15:00Z\",
  \"price\":4500,
  \"boardingGate\":\"A1\",
  \"totalSeats\":180
}" | jq -er '.data.id')

curl -fsS "$API/flights?trips=DEL-BOM&price=4000-5000&travellers=2&sort=price_ASC" |
  jq '.data[] | {id, flightNumber, price, totalSeats}'
curl -fsS "$API/flights/$FLIGHT" | jq '.data'
```

Use the returned flight ID in the [booking walkthrough](https://github.com/akarsh-dhingra/Flight-BookingService#reserve-and-confirm). Reserving two seats on this example flight costs 9000 and takes the remaining count from 180 to 178.

## API reference

All paths below are relative to `/api/v1`. Send request bodies as JSON.

| Method | Path | Behavior |
| --- | --- | --- |
| GET | `/info` | Returns the API liveness message. |
| POST | `/cities` | Creates a city with a unique `name`. Returns 201. |
| POST | `/airports` | Creates an airport from `name`, `code`, numeric `cityId`, and optional `address`. Returns 201. |
| GET | `/airports`, `/airports/:id` | Lists airports or reads one by numeric primary key. |
| DELETE | `/airports/:id` | Deletes one airport by ID. |
| POST | `/airplanes` | Creates an airplane with an alphanumeric `modelNumber` and optional `capacity` (default 0, maximum 1000). Returns 202. |
| GET | `/airplanes`, `/airplanes/:id` | Lists airplanes or reads one by ID. |
| DELETE | `/airplanes/:id` | Deletes one airplane by ID. |
| POST | `/flights` | Creates a scheduled departure. Supply all fields in the example above, including `boardingGate`, which the model requires. Returns 201. |
| GET | `/flights` | Searches flights and includes `airplane_detail`, `departureAirport`, and `arrivalAirport`. |
| GET | `/flights/:id` | Returns the stored flight row. Use this endpoint to read the current price and remaining seats. |
| PATCH | `/flights/:id/seats` | Adjusts remaining inventory. Send `{"seats":2,"dec":true}` to reserve or `{"seats":2,"dec":false}` to return seats. |

The seat endpoint requires a positive integer quantity and a JSON boolean. It returns 400 for an invalid payload or insufficient seats and 404 for a missing flight. Resource responses use the literal key `sucess` with the string value `"true"` or `"false"`, alongside `message`, `data`, and `error`. The info route uses the boolean `success`.

### Flight search parameters

| Parameter | Example | Current behavior |
| --- | --- | --- |
| `trips` | `DEL-BOM` | Exact departure and arrival airport codes, in that order. Identical codes return 400. |
| `price` | `4500` or `4000-5000` | Exact integer price or an inclusive range. |
| `travellers` | `2` | Requires at least this many remaining seats. |
| `tripDate` | `2030-06-01` | Matches a departure at exactly midnight UTC. The 08:00 UTC example above will be omitted by this filter. |
| `sort` | `price_ASC,departureTime_DESC` | Orders by the supplied fields in sequence. |

## Code map

| Path | Responsibility |
| --- | --- |
| [Routes](src/routes/v1) and [middleware](src/middlewares) | Mount the API and validate creation and seat-update requests. |
| [Controllers](src/controllers) and [services](src/services) | Map HTTP fields to operations, build search filters, and format responses. |
| [Flight repository](src/repositories/flight-repository.js) | Joins flight search results and performs the transactional seat adjustment. |
| [Models](src/models) | Define the five entities and their associations. Flight airport references point to `Airport.code`. |

## Improvements

| Current behavior | Proposed improvement |
| --- | --- |
| The airport migrations declare `cityId` twice. Sample flights and seats reference airplane IDs 17–19. | Make migrations replayable from an empty database and resolve seed relationships using inserted records. Verify the full bootstrap in CI. |
| `tripDate` compares departure time to midnight UTC. | Define the search day explicitly and query from its start up to the next day, so morning and evening departures appear. |
| Seat decrements recheck availability under a row lock. Seat returns accept a quantity without tying it to a reservation. The booking service's expiry job only updates its own table. | Give each inventory adjustment a reservation reference, make release safe to retry, and have the expiry worker return held seats. Test simultaneous bookings for the final seat and repeated releases. |
| Flight creation accepts a caller-supplied seat count independently of airplane capacity. | Validate the initial seat allocation against the assigned airplane and preserve that allocation as an upper bound for seat returns. |
| Catalog deletion and inventory adjustment routes are accessible without authentication. The test script is a placeholder. | Restrict catalog writes to administrators and seat adjustments to the booking service. Add integration tests for route filtering, permissions, and seat contention. |
