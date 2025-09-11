# Overview

The Eagle1 whereis-api-v0 implements a sophisticated two-stage data mapping optimization process to convert carrier-specific tracking data into standardized, developer-friendly API responses. This process goes beyond simple data mapping to provide enhanced location information and complete event timelines.

## Two-Stage Optimization Process

### Stage 1: Rule-Based Mapping
The system uses predefined mapping rules that convert carrier-specific status codes to standardized Eagle1 status codes. These rules are continuously refined based on real-world data patterns.

### Stage 2: AI-Powered Optimization
After initial mapping, AI enhancement occurs in two key areas:
- **A) Generate Missing Major Events**: Fills gaps in tracking timelines for both FedEx and SF Express
- **B) Generate Relevant Locations**: Enhances location data, particularly for SF Express shipments

## Carrier-Specific Implementations

### FedEx Data Conversion (fdx.ts)

**Source Data**: FedEx `scanEvents` array with chronological tracking events

**Key Mapping Logic**:
- Primary factors: `derivedStatusCode` and `eventType` 
- Secondary factors: `locationType`, `eventDescription`, `exceptionCode`

**Status Code Mappings**:

| derivedStatusCode | eventType | Conditions | Eagle1 Status |
|-------------------|-----------|------------|---------------|
| IN | OC | - | 3000 |
| IT | DR | - | 3250 |
| IT | DP | Origin facility | 3100 |
| IT | DP | FedEx hub departure | 3250 |
| IT | DP | Other | 3004 |
| IT | AR | Sort facility + "destination" | 3300 |
| IT | AR | Origin facility | 3100 |
| IT | AR | Destination facility | 3300 |
| IT | AR | Other | 3002 |
| IT | IT | Exception code "67" | 3450 |
| IT | IT | Other | 3001 |
| IT | CC | Export operation | 3200 |
| IT | CC | Import operation | 3400 |
| PU | PU | - | 3050 |
| DL | DL | - | 3500 |
| DE | DE | - | 3450 |
| CA | CA | - | 3007 |

### SF Express Data Conversion (sfex.ts)

**Source Data**: SF Express `routes` array with shipment journey data

**Key Mapping Logic**:
- Primary factors: `secondaryStatusCode` and `opCode`
- Secondary factors: `remark` content and `secondaryStatusName`

**Status Code Mappings**:

| secondaryStatusCode | opCode | Conditions | Eagle1 Status |
|---------------------|--------|------------|---------------|
| 101 | 50/54 | - | 3100 |
| 201 | 30 | - | 3001 |
| 201 | 31 | - | 3002 |
| 201 | 36 | - | 3004 |
| 201 | 105 | - | 3250 |
| 201 | 106 | - | 3300 |
| 201 | * | "完成分拣" in remark | 3003 |
| 201 | * | "快件离开" in remark | 3004 |
| 204 | * | "清关中" in status | 3350 |
| 205 | * | "已清关" in status | 3400 |
| 301 | * | "派送中" in status | 3450 |
| 1301 | 70 | - | 3300 |
| 401 | 80 | - | 3500 |

## AI-Powered Enhancements

### Missing Event Generation
The system identifies gaps in tracking timelines and generates appropriate intermediate events to provide complete shipment visibility. This addresses common issues where carriers don't report every status transition.

### Location Optimization (SF Express)
For SF Express shipments, AI enhances location data by:
- Standardizing location names
- Adding geographical context
- Improving location accuracy for better user experience

**Reference**: [SF Express Location Optimization](https://github.com/eagle1-sys/whereis-api-v0/issues/32)

## Implementation Benefits

1. **Standardized Output**: All carriers' data is normalized to Eagle1 status codes
2. **Complete Timelines**: Missing events are intelligently filled in
3. **Enhanced Locations**: Location data is optimized for clarity and usefulness
4. **Continuous Improvement**: Mapping rules evolve based on real-world data patterns

## Developer Integration

The mapping process is transparent to API consumers - they receive:
- Consistent status codes across all carriers
- Complete event timelines without gaps
- Optimized location information
- Standardized response format

## Discussions

- **Issue [#171](https://github.com/eagle1-sys/whereis-api-v0/issues/171)**: Generate missing major events
- **Issue [#179](https://github.com/eagle1-sys/whereis-api-v0/issues/179)**: Explore AI LLM integration for enhanced mapping
- **Issue [#180](https://github.com/eagle1-sys/whereis-api-v0/issues/180)**: Implement 3 versions of data service for different use cases

---

This documentation provides developers with a comprehensive understanding of how Eagle1 optimizes carrier data beyond simple mapping, delivering enhanced, standardized tracking information through intelligent data processing.

Source [discussion summary](Source [discussion summary](https://github.com/eagle1-sys/whereis-api-v0/issues/47#issuecomment-3277018246))