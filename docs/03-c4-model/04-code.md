# C4 Level 4: Code, the core resume data model

This diagram shows the core domain model: the entities in `src/types/resume.ts` and how they relate.
Only the fields the code declares are listed. It is for developers.

```mermaid
classDiagram
    class ResumeData {
        +PersonalInfo personalInfo
        +Role[] experience
        +Project[] projects
        +Skill[] skills
        +Education[] education
        +Certification[] certifications
    }
    class PersonalInfo {
        +string fullName
        +string title
        +string summary
        +string photo
    }
    class Role {
        +string id
        +string title
        +string company
        +boolean current
        +string[] bullets
        +string[] technologies
    }
    class Project {
        +string id
        +string name
        +string[] bullets
        +string repoUrl
        +string liveUrl
    }
    class Skill {
        +string id
        +string name
        +SkillLevel level
        +string category
    }
    class Education {
        +string id
        +string institution
        +string degree
        +string[] coursework
    }
    class Certification {
        +string id
        +string name
        +string issuer
        +string url
    }
    ResumeData "1" *-- "1" PersonalInfo : has
    ResumeData "1" *-- "*" Role : experience
    ResumeData "1" *-- "*" Project : projects
    ResumeData "1" *-- "*" Skill : skills
    ResumeData "1" *-- "*" Education : education
    ResumeData "1" *-- "*" Certification : certifications
```

The types are declared in `src/types/resume.ts`. The `SkillLevel` values are beginner, intermediate,
advanced and expert. The `TemplateId` values are the five template ids: modern-tech,
classic-executive, two-column-creative, ats-minimal and elegant-cream. `EMPTY_RESUME` is the initial
value of the store. The photo field holds a JPEG data URL, and no other field holds a binary value.
The ATS score types (`ATSResult`, `ATSCategoryScore`) are not persisted and are not shown here.

**Evidence:** `src/types/resume.ts`, `src/store/useResumeStore.ts`
