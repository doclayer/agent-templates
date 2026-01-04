# CV Screener Examples

This directory contains example inputs and outputs for the CV Screener agent template.

## Schema Fields

### Required Fields

| Field | Type | Description |
|-------|------|-------------|
| `name` | string | Full legal name of the candidate |
| `skills` | array[string] | List of technical and soft skills |
| `experience_years` | number | Total years of professional experience |

### Optional Fields

| Field | Type | Description |
|-------|------|-------------|
| `title` | string | Current or most recent job title |
| `email` | string | Primary email address (validated format) |
| `phone` | string | Phone number, preferably E.164 format |
| `location` | string | Current location (City, State/Province, Country) |
| `experience` | array[object] | List of work experience entries |
| `education` | array[object] | List of educational qualifications |
| `certifications` | array[object] | Professional certifications |
| `languages` | array[object] | Languages with proficiency levels |

### Experience Object Structure

```json
{
  "company": "Company Name",
  "title": "Job Title",
  "start_date": "2020-01",
  "end_date": "present",
  "responsibilities": ["Key achievement 1", "Key achievement 2"]
}
```

### Education Object Structure

```json
{
  "institution": "University Name",
  "degree": "BS",
  "field": "Computer Science",
  "graduation_date": "2018-05",
  "gpa": "3.8"
}
```

## Examples

### 001 - Standard Software Engineer Resume
A typical technology sector resume with clear work history, education, and skills.

### 002 - Career Changer with Gaps
An edge case showing a candidate transitioning from finance to technology with employment gaps.

## Formatting Rules

- **Dates**: ISO 8601 format (YYYY-MM-DD, YYYY-MM, or YYYY)
- **Phone**: E.164 format when possible (+1-555-123-4567)
- **Skills**: Alphabetically sorted, deduplicated, normalized
- **Experience Years**: Integer, calculated from work history
