<!-- Docs for Bitsight Vulnerabilities Integration -->
# Bitsight Vulnerabilities Integration

This integration collects vulnerability exposure data from the Bitsight Threats API.

## Data Streams

- **bitsight_vulnerabilities.vulnerability** — Pulls vulnerabilities, company exposures, and evidence items.

## Requirements

- Elasticsearch & Kibana ≥ 8.17.3
- Bitsight API Token

## Setup

1. Install the integration in Kibana.
2. Provide the Bitsight API Base URL and API Token.
3. Configure the polling interval, batch size, and lookback interval.

## Logs

### Vulnerability

This is the `vulnerability` dataset.

An example event for `vulnerability` looks as following:

```json
{
    "@timestamp": "2025-05-06T00:00:00.000Z",
    "bitsight": {
        "company": {
            "company_guid": "00000000-1111-2222-3333-444444444444",
            "company_name": "ACME Security Solutions GmbH",
            "detection_types": [
                "standard"
            ],
            "evidence_certainty": "LIKELY",
            "evidence_tags": [
                {
                    "name": "Detected recently",
                    "slug": "DETECTED_RECENTLY"
                }
            ],
            "exposure_detection": "MITIGATED",
            "first_seen_date": "2024-02-12",
            "last_seen_date": "2024-06-11",
            "logo": "https://example.com/assets/logo-placeholder.png",
            "tier": 1,
            "tier_name": "Tier 1"
        },
        "evidence": {
            "certainty": "LIKELY",
            "detection_type": "standard",
            "evidence_tag": {
                "name": "Detected recently",
                "slug": "DETECTED_RECENTLY"
            },
            "exposure_detection": "MITIGATED",
            "first_seen_date": "2024-02-28",
            "identifier": "198.51.100.42:443",
            "last_seen_date": "2024-06-07"
        },
        "threat": {
            "category": {
                "name": "vulnerability",
                "slug": "vulnerability"
            },
            "dve": {
                "cti_attributes": [
                    {
                        "name": "Anonymous",
                        "slug": "is_scanned_by_anonymous_attribute"
                    }
                ],
                "highest_score": 7.51,
                "highest_score_date": "2020-02-07T00:00:00",
                "score": 3.62
            },
            "epss": {
                "percentile": 10.9,
                "score": 0.0
            },
            "evidence_certainty": "LIKELY",
            "exposed_count": 18,
            "exposure_trend": -1,
            "first_seen_date": "2024-02-12",
            "guid": "a3b72081-96e9-453b-866c-1cba110769e7",
            "last_seen_date": "2025-05-06",
            "mitigated_count": 10,
            "name": "CVE-2013-0941",
            "questionnaires_sent": null,
            "severity": {
                "details": "CVSS 2.1",
                "level": "Minor"
            },
            "support_started_date": "2024-03-05"
        }
    },
    "event": {
        "original": "{\"threat\":{\"guid\":\"a3b72081-96e9-453b-866c-1cba110769e7\",\"name\":\"CVE-2013-0941\",\"first_seen_date\":\"2024-02-12\",\"last_seen_date\":\"2025-05-06\",\"severity\":{\"level\":\"Minor\",\"details\":\"CVSS 2.1\"},\"category\":{\"name\":\"vulnerability\",\"slug\":\"vulnerability\"},\"support_started_date\":\"2024-03-05\",\"exposed_count\":18,\"mitigated_count\":10,\"exposure_trend\":-1,\"questionnaires_sent\":null,\"epss\":{\"score\":0.0,\"percentile\":10.9},\"dve\":{\"score\":3.62,\"highest_score\":7.51,\"highest_score_date\":\"2020-02-07T00:00:00\",\"cti_attributes\":[{\"name\":\"Anonymous\",\"slug\":\"is_scanned_by_anonymous_attribute\"}]},\"evidence_certainty\":\"LIKELY\"},\"company\":{\"company_name\":\"ACME Security Solutions GmbH\",\"evidence_certainty\":\"LIKELY\",\"exposure_detection\":\"MITIGATED\",\"first_seen_date\":\"2024-02-12\",\"last_seen_date\":\"2024-06-11\",\"company_guid\":\"00000000-1111-2222-3333-444444444444\",\"tier\":1,\"tier_name\":\"Tier 1\",\"logo\":\"https://example.com/assets/logo-placeholder.png\",\"detection_types\":[\"standard\"],\"evidence_tags\":[{\"name\":\"Detected recently\",\"slug\":\"DETECTED_RECENTLY\"}]},\"evidence\":{\"identifier\":\"198.51.100.42:443\",\"certainty\":\"LIKELY\",\"exposure_detection\":\"MITIGATED\",\"detection_type\":\"standard\",\"first_seen_date\":\"2024-02-28\",\"last_seen_date\":\"2024-06-07\",\"evidence_tag\":{\"name\":\"Detected recently\",\"slug\":\"DETECTED_RECENTLY\"}}}"
    },
    "host": {
        "ip": [
            "198.51.100.42"
        ]
    },
    "tags": [
        "preserve_original_event"
    ],
    "vulnerability": {
        "category": [
            "ACME Security Solutions GmbH"
        ],
        "created_date": "2024-02-12T00:00:00.000Z",
        "id": "CVE-2013-0941",
        "published_date": "2024-03-05T00:00:00.000Z",
        "scanner": {
            "vendor": "Bitsight"
        },
        "score": {
            "version": "2.1"
        },
        "severity": "Low",
        "status": "resolved",
        "updated_date": "2025-05-06T00:00:00.000Z"
    }
}
```

**Exported fields**

| Field | Description | Type |
|---|---|---|
| @timestamp | Event timestamp. | date |
| bitsight.company.company_guid | Company GUID | keyword |
| bitsight.company.company_name | Company name | keyword |
| bitsight.company.detection_types | How the data was collected | keyword |
| bitsight.company.evidence_certainty | Certainty level of the company’s evidence | keyword |
| bitsight.company.evidence_tags.name | Evidence tag name | keyword |
| bitsight.company.evidence_tags.slug | Evidence tag slug | keyword |
| bitsight.company.exposure_detection | Company’s exposure detection status | keyword |
| bitsight.company.first_seen_date | Date when this threat first affected the company | date |
| bitsight.company.last_seen_date | Date when this threat was last seen for the company | date |
| bitsight.company.logo | URL of the company logo | keyword |
| bitsight.company.tier | Tier the company belongs to | float |
| bitsight.company.tier_name | Tier name (if any) | keyword |
| bitsight.evidence.certainty | Certainty level of this evidence | keyword |
| bitsight.evidence.detection_type | How the evidence was collected | keyword |
| bitsight.evidence.evidence_tag.name | Evidence tag name | keyword |
| bitsight.evidence.evidence_tag.slug | Evidence tag slug | keyword |
| bitsight.evidence.exposure_detection | Exposure detection status for this evidence | keyword |
| bitsight.evidence.first_seen_date | Date when this evidence was first seen | date |
| bitsight.evidence.identifier | Asset identifier (e.g. “IP:port”) | keyword |
| bitsight.evidence.last_seen_date | Date when this evidence was last seen | date |
| bitsight.threat.category.name | Category name | keyword |
| bitsight.threat.category.slug | Category slug | keyword |
| bitsight.threat.dve.cti_attributes.name | CTI attribute name | keyword |
| bitsight.threat.dve.cti_attributes.slug | CTI attribute slug | keyword |
| bitsight.threat.dve.highest_score | Highest recorded DVE score | float |
| bitsight.threat.dve.highest_score_date | Date of highest DVE score | date |
| bitsight.threat.dve.score | DVE score | float |
| bitsight.threat.epss.percentile | EPSS percentile | float |
| bitsight.threat.epss.score | EPSS score | float |
| bitsight.threat.evidence_certainty | Overall certainty for this threat’s evidence | keyword |
| bitsight.threat.exposed_count | Number of companies observed to have evidence of exposure | integer |
| bitsight.threat.exposure_trend | Change in exposure count over the last 14 days | integer |
| bitsight.threat.first_seen_date | Date when this threat was first seen | date |
| bitsight.threat.guid | Unique threat GUID | keyword |
| bitsight.threat.last_seen_date | Date when threat data was last available | date |
| bitsight.threat.mitigated_count | Number of companies with evidence of mitigation | integer |
| bitsight.threat.name | Threat name (e.g. CVE-ID) | keyword |
| bitsight.threat.questionnaires_sent | Number of questionnaires sent (when expanded) | integer |
| bitsight.threat.severity.details | CVSS score details (e.g. “CVSS 2.1”) | keyword |
| bitsight.threat.severity.level | Bitsight severity level | keyword |
| bitsight.threat.support_started_date | Date when this threat was first supported in Bitsight | date |
| data_stream.dataset | Data stream dataset. | constant_keyword |
| data_stream.namespace | Data stream namespace. | constant_keyword |
| data_stream.type | Data stream type. | constant_keyword |
| vulnerability.category | Category of the vulnerability regarding the product or service affected. | keyword |
| vulnerability.category.text | Multi-field of `vulnerability.category`. | text |
| vulnerability.classification | Classification type of the vulnerability. | keyword |
| vulnerability.created_date | Date when the vulnerability was first identified. | date |
| vulnerability.description | Detailed description of the vulnerability. | text |
| vulnerability.exploit_available | Indicates whether an exploit is available. | keyword |
| vulnerability.id | Unique identifier for the vulnerability. | keyword |
| vulnerability.instance_id | Instance-specific identifier of the vulnerability. | keyword |
| vulnerability.published_date | Date when the vulnerability was published. | date |
| vulnerability.reference | References or links related to the vulnerability. | text |
| vulnerability.scanner.vendor | Vendor of the vulnerability scanner. | keyword |
| vulnerability.score.base | CVSS base score. | float |
| vulnerability.score.version | CVSS version used for scoring. | keyword |
| vulnerability.severity | Severity rating of the vulnerability. | keyword |
| vulnerability.status | Current status of the vulnerability. | keyword |
| vulnerability.updated_date | Date when the vulnerability was last updated. | date |
| vulnerability.vector | CVSS vector string. | keyword |
