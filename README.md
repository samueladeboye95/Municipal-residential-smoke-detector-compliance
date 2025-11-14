# Municipal Residential Smoke Detector Compliance

A blockchain-based fire safety platform requiring detector installation, conducting inspections, and ensuring residential fire protection through transparent compliance tracking.

## Overview

This smart contract system enables municipalities to enforce smoke detector compliance requirements, track residential installations, conduct inspections, document violations, coordinate corrections, and ultimately prevent fire-related deaths through systematic oversight.

## Key Features

### Installation Management
- **Requirement Tracking**: Monitor smoke detector installation requirements for all residential properties
- **Compliance Status**: Track installation completion and detector registration
- **Property Records**: Maintain comprehensive property-level compliance data

### Inspection Coordination
- **Scheduled Inspections**: Coordinate regular compliance verification visits
- **Inspector Assignment**: Manage certified inspector assignments to properties
- **Inspection Documentation**: Record inspection findings and compliance status

### Violation Management
- **Violation Documentation**: Log non-compliance instances with detailed evidence
- **Severity Classification**: Categorize violations by risk level and urgency
- **Violation History**: Track historical compliance issues per property

### Correction Coordination
- **Corrective Actions**: Coordinate required installations and repairs
- **Deadline Tracking**: Monitor correction completion timelines
- **Re-inspection Scheduling**: Coordinate follow-up verification visits

### Compliance Reporting
- **Property Status**: Query current compliance status for any residential address
- **Municipal Statistics**: Generate area-wide compliance metrics
- **Trend Analysis**: Track compliance improvement over time

## Smart Contract Architecture

### Core Data Structures

**Property Registration**
- Property identifier and address
- Owner information
- Installation requirements
- Compliance status
- Last inspection date

**Detector Records**
- Detector type and location
- Installation date
- Last maintenance date
- Battery status
- Compliance certification

**Inspection Records**
- Inspection identifier
- Inspector credentials
- Inspection date and time
- Findings and status
- Required corrections

**Violation Records**
- Violation type and severity
- Documentation timestamp
- Evidence references
- Correction deadline
- Resolution status

## Use Cases

### For Municipal Authorities
- Enforce fire safety regulations systematically
- Track compliance across residential properties
- Coordinate inspector assignments efficiently
- Generate compliance reports for oversight

### For Property Owners
- Verify compliance status
- Track inspection history
- Monitor correction requirements
- Demonstrate fire safety compliance

### For Inspectors
- Access property inspection schedules
- Document inspection findings
- Track assigned properties
- Report violations efficiently

### For Fire Safety Officials
- Monitor municipal fire safety compliance
- Identify high-risk areas
- Track violation trends
- Coordinate safety improvements

## Technical Specifications

### Blockchain Platform
- **Platform**: Stacks Blockchain
- **Language**: Clarity
- **Contract Type**: Smart contract with data storage and logic

### Key Functions
- `register-property`: Register residential property for compliance tracking
- `install-detector`: Record smoke detector installation
- `schedule-inspection`: Coordinate compliance inspection
- `document-inspection`: Record inspection findings
- `log-violation`: Document compliance violation
- `coordinate-correction`: Initiate corrective action
- `verify-correction`: Confirm violation resolution
- `check-compliance`: Query property compliance status

## Security & Privacy

### Data Protection
- Property owner information privacy protection
- Inspection record access controls
- Violation documentation security
- Inspector credential verification

### Access Control
- Role-based function access (municipal staff, inspectors, property owners)
- Inspector certification verification
- Property owner authorization requirements
- Administrative oversight controls

## Getting Started

### Prerequisites
- Clarinet CLI installed
- Stacks wallet for deployment
- Understanding of Clarity smart contracts

### Installation

```bash
# Clone repository
git clone https://github.com/samueladeboye95/Municipal-residential-smoke-detector-compliance.git

# Navigate to project directory
cd Municipal-residential-smoke-detector-compliance

# Check contract syntax
clarinet check

# Run tests
clarinet test
```

### Deployment

```bash
# Deploy to testnet
clarinet deploy --testnet

# Deploy to mainnet
clarinet deploy --mainnet
```

## Contract Interaction

### Register Property
```clarity
(contract-call? .smoke-detector-enforcer register-property 
  property-id 
  owner-principal 
  address-data)
```

### Schedule Inspection
```clarity
(contract-call? .smoke-detector-enforcer schedule-inspection 
  property-id 
  inspector-principal 
  inspection-date)
```

### Document Violation
```clarity
(contract-call? .smoke-detector-enforcer log-violation 
  property-id 
  violation-type 
  severity 
  evidence-hash)
```

## Compliance Workflow

1. **Property Registration**: Municipal staff register residential properties requiring compliance
2. **Installation Tracking**: Property owners report detector installations
3. **Inspection Scheduling**: System coordinates compliance verification visits
4. **Inspection Documentation**: Inspectors record findings and compliance status
5. **Violation Management**: Non-compliance instances are documented and tracked
6. **Correction Coordination**: Required installations/repairs are coordinated
7. **Re-inspection**: Follow-up inspections verify correction completion
8. **Compliance Reporting**: System generates compliance statistics and reports

## Benefits

### Public Safety
- Systematic fire safety enforcement
- Reduced fire-related deaths
- Improved residential fire protection
- Proactive safety compliance

### Operational Efficiency
- Streamlined inspection coordination
- Automated compliance tracking
- Efficient violation management
- Reduced administrative overhead

### Transparency & Accountability
- Immutable compliance records
- Transparent inspection documentation
- Clear violation tracking
- Auditable correction processes

## Development Roadmap

- [x] Core compliance tracking functionality
- [x] Property registration system
- [x] Inspection coordination features
- [x] Violation management system
- [ ] Integration with municipal property databases
- [ ] Mobile application for inspectors
- [ ] Automated notification system
- [ ] Analytics dashboard for fire safety officials

## Contributing

Contributions to improve the Municipal Residential Smoke Detector Compliance system are welcome. Please submit pull requests or open issues for bugs and feature requests.

## License

This project is licensed under the MIT License.

## Contact

For questions or support regarding this fire safety compliance platform, please open an issue in the repository.

## Acknowledgments

Built to support municipal fire safety enforcement efforts and protect lives through systematic smoke detector compliance monitoring.
