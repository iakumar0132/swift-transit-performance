# SWIFT Assignment – Transit Performance Analysis

## 1. Dataset

- Input file: `data/Swift Assignment 4 - Dataset (2).json`
- Each record contains FedEx-style tracking information with `trackDetails`, `events`, and `datesOrTimes`.

## 2. Tools & Libraries

- Python 3
- Jupyter Notebook
- Libraries: `pandas`, `numpy`, `pytz`, `json`, `datetime`

## 3. Approach

### a) Loading & Exploration

- Loaded the JSON into Python and inspected the `trackDetails` and `events` structure.
- Confirmed key fields: `trackingNumber`, `service`, `carrierCode`, `shipperAddress`, `destinationAddress`, `deliveryLocationType`, `events`, `datesOrTimes`.

### b) Timestamp Handling

- Implemented a `parse_timestamp` function to handle:
  - MongoDB-style `{"$numberLong": "..."}` epoch milliseconds.
  - ISO datetime strings with and without timezone.
- All timestamps are converted to timezone-aware `Asia/Kolkata` (IST) datetimes.

### c) Transit Flattening

For each shipment:

- Extracted identifiers: tracking number, service type/description, carrier code.
- Extracted weight (normalized to kg), packaging type.
- Extracted origin and destination (city, state, pincode) from `shipperAddress` and `destinationAddress`.
- Flattened `events` including event type, description, timestamp, city/state/pincode, and arrival location.

### d) Transit Metrics

Per shipment:

- **Pickup time**: earliest among `ACTUAL_PICKUP`, `ACTUAL_TENDER`, or PU event.
- **Delivery time**: latest `ACTUAL_DELIVERY` or DL event.
- **Total transit hours**: difference between delivery and pickup in hours.
- **Facility touchpoints**: distinct `arrivalLocation` values containing `"FACILITY"`.
- **In-transit events**: count of `eventType == "IT"`.
- **Time in inter-facility transit**: sum of time gaps between consecutive facility events.
- **Average hours per facility**: `total_transit_hours / num_facilities_visited` (when valid).
- **Service classification**: `is_express_service = True` if `service.type` contains `"EXPRESS"`.
- **Delivery characteristics**:
  - `delivery_location_type` from `deliveryLocationType`.
  - `num_out_for_delivery_attempts`: count events where `eventType == "OD"` or description mentions "out for delivery" / "vehicle for delivery".
  - `first_attempt_delivery`: true if exactly one out-for-delivery attempt.

### e) Edge Cases

- Handled missing/empty `events` arrays.
- Ignored events with null timestamps.
- Removed duplicate events (same timestamp, event type, arrival location, and description).
- Defaulted pickup/delivery times to first/last event if explicit pickup/delivery times were missing.

## 4. Outputs

### `output/transit_performance_detailed.csv`

One row per shipment with:

- Tracking and service fields.
- Weight and packaging.
- Origin and destination.
- Pickup and delivery timestamps in IST.
- Transit time metrics and facility touchpoints.
- Delivery behaviour (out-for-delivery attempts, first-attempt flag).

### `output/transit_performance_summary.csv`

Aggregated metrics:

- Overall transit stats (avg/median/stddev/min/max transit hours).
- Facility metrics (avg/median/mode facilities, avg/median hours per facility).
- Service-type comparison (avg transit hours, avg facilities, shipment counts per service type).
- Delivery performance (percent first-attempt deliveries, avg out-for-delivery attempts).

## 5. How to Run

1. Install dependencies:
   ```bash
   pip install jupyter pandas numpy pytz
   ```
