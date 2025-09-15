# Smart Energy Grid Anti-Fraud Monitoring System

A comprehensive blockchain-based energy grid management platform that provides real-time monitoring of electricity consumption across distributed smart meter networks. The system employs advanced machine learning algorithms for anomaly detection, automated fraud prevention, and transparent penalty enforcement to protect utility companies and consumers from energy theft and grid manipulation.

## Core Capabilities

- **Distributed Smart Meter Network Management**: Register and manage smart meters across the grid
- **Real-time Consumption Anomaly Detection**: Monitor energy usage patterns and detect suspicious activity
- **Automated Fraud Investigation and Penalty Assessment**: Automatically trigger investigations for anomalous consumption
- **Transparent Audit Trails**: Maintain immutable records for regulatory compliance
- **Multi-stakeholder Access Control**: Role-based permissions for administrators, operators, and device owners
- **Financial Penalty Collection and Treasury Management**: Automated penalty collection and fund management

## System Architecture

### Smart Contract Components

#### Data Structures
- **Smart Meter Registry**: Primary device registration and metadata storage
- **Consumption Data Archive**: Historical energy consumption records
- **Fraud Investigation Database**: Active and resolved fraud cases
- **Authorized Grid Operators**: Access control for utility operators
- **Owner Device Portfolios**: Device ownership tracking

#### Access Control Roles
- **Contract Administrator**: Full system access and configuration
- **Grid Operators**: Authorized to record consumption data and manage investigations
- **Device Owners**: Can view their device data and manage device status

## Anomaly Detection System

### Risk Assessment Thresholds
- **Low Risk**: 50% above baseline consumption
- **Medium Risk**: 100% above baseline consumption  
- **High Risk**: 200% above baseline consumption

### Penalty Structure
- **Low Severity**: 1 STX penalty
- **Medium Severity**: 5 STX penalty
- **High Severity**: 10 STX penalty

## Key Functions

### Administrative Functions

#### `grant-operator-access(operator-address)`
Grants operational access to a new grid operator.
- **Access**: Contract administrator only
- **Parameters**: `operator-address` (principal) - Wallet address of the operator
- **Returns**: Success confirmation

#### `revoke-operator-access(operator-address)`
Revokes operational access from a grid operator.
- **Access**: Contract administrator only
- **Parameters**: `operator-address` (principal) - Wallet address of the operator
- **Returns**: Success confirmation

#### `register-smart-meter-device(device-owner-address, device-installation-address)`
Registers a new smart meter device in the grid network.
- **Access**: Contract administrator only
- **Parameters**: 
  - `device-owner-address` (principal) - Device owner's wallet address
  - `device-installation-address` (string-ascii 100) - Physical installation address
- **Returns**: New device ID

#### `withdraw-treasury-funds(withdrawal-amount-microstx)`
Withdraws funds from the contract treasury.
- **Access**: Contract administrator only
- **Parameters**: `withdrawal-amount-microstx` (uint) - Amount to withdraw in microSTX
- **Returns**: Success confirmation

### Operational Functions

#### `record-energy-consumption(device-identifier, energy-reading-kwh)`
Records energy consumption data and performs fraud analysis.
- **Access**: Administrators and authorized grid operators
- **Parameters**:
  - `device-identifier` (uint) - Smart meter device ID
  - `energy-reading-kwh` (uint) - Energy consumption reading in kWh
- **Returns**: Processing result with anomaly detection information

#### `disable-meter-device(device-identifier)`
Disables a smart meter device.
- **Access**: Administrators and device owners
- **Parameters**: `device-identifier` (uint) - Device ID to disable
- **Returns**: Success confirmation

#### `enable-meter-device(device-identifier)`
Enables a previously disabled smart meter device.
- **Access**: Contract administrator only
- **Parameters**: `device-identifier` (uint) - Device ID to enable
- **Returns**: Success confirmation

#### `resolve-fraud-investigation(case-identifier)`
Resolves a fraud investigation case and collects penalty payment.
- **Access**: Any user (penalty payer)
- **Parameters**: `case-identifier` (uint) - Investigation case ID
- **Returns**: Success confirmation

### Query Functions

#### `get-device-registration-info(device-identifier)`
Retrieves complete device registration information.
- **Parameters**: `device-identifier` (uint) - Device ID to query
- **Returns**: Device registration record or none

#### `get-consumption-history-record(device-identifier, sequence-number)`
Retrieves historical consumption data entry.
- **Parameters**: 
  - `device-identifier` (uint) - Device ID
  - `sequence-number` (uint) - Reading sequence number
- **Returns**: Consumption record or none

#### `get-investigation-case-info(case-identifier)`
Retrieves fraud investigation case information.
- **Parameters**: `case-identifier` (uint) - Case ID to query
- **Returns**: Investigation case record or none

#### `get-system-statistics()`
Returns comprehensive system statistics.
- **Returns**: Object containing total devices, penalties, treasury balance, and next IDs

#### `check-operator-authorization(operator-address)`
Checks if an address has grid operator authorization.
- **Parameters**: `operator-address` (principal) - Address to check
- **Returns**: Boolean authorization status

#### `get-owner-device-count(owner-address)`
Gets the number of devices owned by an address.
- **Parameters**: `owner-address` (principal) - Owner address to query
- **Returns**: Number of owned devices

#### `get-device-anomaly-score(device-identifier)`
Calculates current anomaly score for a device.
- **Parameters**: `device-identifier` (uint) - Device ID to analyze
- **Returns**: Deviation percentage score

#### `verify-device-ownership(device-identifier, claimed-owner-address)`
Verifies device ownership credentials.
- **Parameters**:
  - `device-identifier` (uint) - Device ID to verify
  - `claimed-owner-address` (principal) - Address claiming ownership
- **Returns**: Boolean ownership verification

## Error Codes

- **u100**: Unauthorized access
- **u101**: Resource not found
- **u102**: Duplicate entry
- **u103**: Invalid parameters
- **u104**: Insufficient funds
- **u105**: Operation forbidden
- **u106**: Device disabled
- **u107**: Case already resolved
- **u108**: Invalid wallet address
- **u109**: Ownership verification failed

## System Limitations

- **Maximum Device ID**: 999,999
- **Maximum Case ID**: 999,999
- **Maximum Address Length**: 100 characters
- **Minimum Energy Reading**: 1 kWh

## Deployment Requirements

- Stacks blockchain environment
- STX token support for penalty payments
- Administrative wallet for contract deployment

## Security Features

- Role-based access control
- Input validation and sanitization
- Overflow protection
- Ownership verification
- Treasury protection mechanisms

## Compliance and Audit

The system maintains complete audit trails for all operations including:
- Device registration and management
- Energy consumption records
- Fraud investigation cases
- Penalty collections
- Treasury transactions

All data is immutably stored on the blockchain for regulatory compliance and transparency.

## Getting Started

1. Deploy the contract to the Stacks blockchain
2. Grant operator access to authorized utility companies
3. Register smart meter devices for monitoring
4. Begin recording energy consumption data
5. Monitor for fraud cases and resolve as needed