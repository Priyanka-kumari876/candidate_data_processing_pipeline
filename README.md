# Multi-Source Candidate Data Transformer

An enterprise-grade, deterministic ETL ingestion pipeline built to ingest candidate information from multiple structured and unstructured data sources, resolve entity matching conflicts, and output a canonical candidate profile.

## Key Architectural Decisions

[Source Inputs] ---> [Data Parsers] ---> [Data Normalizers] ---> [Pipeline Engine] ---> [Canonical Profile] ---> [Output Projector]

1. **Strict Type Safety & Enforcement**: Built using `Pydantic v2` models to ensure malformed inputs or unintended type mutations are caught instantly at runtime before database entry points.
2. **Deterministic Priority Overrides**: Implements strict rule-based hierarchies (e.g., ATS entries override unverified social hooks) to ensure data transformations are reproducible and predictable.
3. **Traceable Provenance**: Every field modification tracks its origin source and internal consolidation method, supporting transparent auditing for automated data tracking.
4. **Decoupled Projection Layer**: The canonical candidate schema remains separate from custom output requests. A runtime translation utility allows end-users to rename paths, isolate items, and change target formats without modifying underlying business logic.

## Start Guide

1. Clone the Repository

```
git clone   https://github.com/Priyanka-kumari876/candidate_data_processing_pipeline.git

```

2. Go Inside Folder

```
cd candidate_data_processing_pipeline
```

3. Create a virtual environment

```
python -m venv myenv
```

4. Activate Virtual Environment(Windows)

```
./myenv/Scripts/activate
```

5. Install Dependencies

```
pip install -r requirements.txt
```

6. Execute file

```
python main.py
```

7. Run tests

```
pytest tests/
```

## Sample Inputs

<details>
<summary><b>ATS JSON</b></summary>

```json
{
  "contact_info": {
    "name": "Priyanka Kumari",
    "cell_phone": "+91 98354 29774",
    "email": "priyanka22600823@gmail.com"
  },
  "location_data": {
    "city_name": "Aurangabad",
    "state": "Bihar",
    "country": "India"
  },
  "tagged_skills": [
    "Python",
    "Angular",
    "Node.js",
    ".NET",
    "OpenCV",
    "Computer Vision"
  ],
  "work_history": [
    {
      "employer": "Indian Institute of Technology Guwahati",
      "role": "Research Intern",
      "from_date": "2025-05",
      "to_date": "2025-06",
      "desc": "Conducted rigorous research and technical evaluation of low-power data communication frameworks."
    }
  ],
  "education_history": [
    {
      "institution": "National Institute of Technology Mizoram",
      "degree": "B.Tech",
      "major": "Computer Science and Engineering",
      "grad_year": "2027"
    }
  ]
}
```

</details>

<details>
<summary><b>GitHub API Response</b></summary>

```json
{
  "name": "Priyanka Kumari",
  "email": "priyanka22600823@gmail.com",
  "html_url": "[https://github.com/Priyanka-kumari876](https://github.com/Priyanka-kumari876)",
  "bio": "Computer Science undergrad at NIT Mizoram specializing in full-stack architectures (.NET, Angular) and local AI agent deployment.",
  "blog": "[https://linkedin.com/in/priyanka-kumari-ba6476337](https://linkedin.com/in/priyanka-kumari-ba6476337)",
  "public_repos": 14,
  "languages": ["Python", "JavaScript", "C++", "C#", "HTML", "CSS"]
}
```

</details>

<details>
<summary><b>Runtime Projection Configuration</b></summary>

```json
{
  "fields": [
    {
      "path": "full_name",
      "type": "string",
      "required": true
    },
    {
      "path": "primary_email",
      "from": "emails[0]",
      "type": "string",
      "required": true
    },
    {
      "path": "github_link",
      "from": "links.github",
      "type": "string"
    },
    {
      "path": "years_experience",
      "type": "number"
    },
    {
      "path": "skills",
      "type": "array"
    }
  ],
  "include_confidence": true,
  "on_missing": "null"
}
```

</details>

## Expected Output

<details>
<summary><b>Canonical Candidate Profile</b></summary>

```json
{
  "candidate_id": "cand_001",
  "full_name": "Priyanka Kumari",
  "emails": ["priyanka22600823@gmail.com"],
  "phones": ["+919835429774"],
  "location": {
    "city": "Aurangabad",
    "region": "Bihar",
    "country": "INDIA"
  },
  "links": {
    "linkedin": "[https://linkedin.com/in/priyanka-kumari-ba6476337](https://linkedin.com/in/priyanka-kumari-ba6476337)",
    "github": "[https://github.com/Priyanka-kumari876](https://github.com/Priyanka-kumari876)",
    "portfolio": null,
    "other": []
  },
  "headline": "Computer Science undergrad at NIT Mizoram specializing in full-stack architectures (.NET, Angular) and local AI agent deployment.",
  "years_experience": 0.1,
  "skills": [
    {
      "name": "Python",
      "confidence": 1.0,
      "sources": ["ats_json", "github_api"]
    },
    {
      "name": "Angular",
      "confidence": 0.9,
      "sources": ["ats_json"]
    },
    {
      "name": "Node.js",
      "confidence": 0.9,
      "sources": ["ats_json"]
    },
    {
      "name": ".NET",
      "confidence": 0.9,
      "sources": ["ats_json"]
    },
    {
      "name": "OpenCV",
      "confidence": 0.9,
      "sources": ["ats_json"]
    },
    {
      "name": "Computer Vision",
      "confidence": 0.9,
      "sources": ["ats_json"]
    }
  ],
  "experience": [
    {
      "company": "Indian Institute of Technology Guwahati",
      "title": "Research Intern",
      "start": "2025-05",
      "end": "2025-06",
      "summary": "Conducted rigorous research and technical evaluation of low-power data communication frameworks."
    }
  ],
  "education": [
    {
      "institution": "National Institute of Technology Mizoram",
      "degree": "B.Tech",
      "field": "Computer Science and Engineering",
      "end_year": "2027"
    }
  ],
  "provenance": [
    {
      "field": "full_name",
      "source": "ats_json",
      "method": "priority_override"
    },
    {
      "field": "headline",
      "source": "github_api",
      "method": "priority_override"
    },
    {
      "field": "location",
      "source": "ats_json",
      "method": "struct_merge"
    },
    {
      "field": "emails[priyanka22600823@gmail.com]",
      "source": "ats_json",
      "method": "append_unique"
    },
    {
      "field": "phones[+919835429774]",
      "source": "ats_json",
      "method": "append_unique"
    },
    {
      "field": "links.github",
      "source": "github_api",
      "method": "dict_merge"
    },
    {
      "field": "links.linkedin",
      "source": "github_api",
      "method": "dict_merge"
    },
    {
      "field": "experience[Indian Institute of Technology Guwahati]",
      "source": "ats_json",
      "method": "append_unique_struct"
    },
    {
      "field": "education[National Institute of Technology Mizoram]",
      "source": "ats_json",
      "method": "append_unique_struct"
    }
  ],
  "overall_confidence": 0.92
}
```

</details>

<details>
<summary><b>Runtime Projected Output</b></summary>

```json
{
  "full_name": "Priyanka Kumari",
  "primary_email": "priyanka22600823@gmail.com",
  "github_link": "https://github.com/Priyanka-kumari876",
  "years_experience": 0.1,
  "skills": [
    {
      "name": "Python",
      "confidence": 1.0,
      "sources": ["ats_json", "github_api"]
    },
    {
      "name": "Angular",
      "confidence": 0.9,
      "sources": ["ats_json"]
    },
    {
      "name": "Node.js",
      "confidence": 0.9,
      "sources": ["ats_json"]
    },
    {
      "name": ".NET",
      "confidence": 0.9,
      "sources": ["ats_json"]
    },
    {
      "name": "OpenCV",
      "confidence": 0.9,
      "sources": ["ats_json"]
    },
    {
      "name": "Computer Vision",
      "confidence": 0.9,
      "sources": ["ats_json"]
    }
  ],
  "overall_confidence": 0.92
}
```

</details>

## Testing

Run the complete test suite:

```bash
pytest tests/
```

<details>
<summary><b>Current Test Coverage</b></summary>

- ✅ ATS parser
- ✅ GitHub parser
- ✅ Phone normalization (E.164)
- ✅ Location normalization (ISO-3166)
- ✅ Duplicate email & phone resolution
- ✅ Rule-based priority overrides
- ✅ Provenance tracking
- ✅ Confidence score calculation
- ✅ Runtime projection
- ✅ Pydantic validation
- ✅ End-to-end pipeline execution

</details>

All tests pass successfully.
