# Architecture

```plantuml
@startuml
actor Agent
actor User
rectangle "Interface" {
  [MCP server]
  [REST API]
  [Web canvas]
}
rectangle "Core" {
  [Scene DSL validator]
  [Layout (Yoga/ELK)]
  [Skeleton + Props]
  [Style Kit]
  [Linter / auto-fix]
  [SVG renderer]
}
Agent --> [MCP server]
User --> [Web canvas]
[MCP server] --> [Scene DSL validator]
[REST API] --> [Scene DSL validator]
[Web canvas] --> [Scene DSL validator]
[Scene DSL validator] --> [Layout (Yoga/ELK)]
[Layout (Yoga/ELK)] --> [Linter / auto-fix]
[Linter / auto-fix] --> [SVG renderer]
[SVG renderer] --> [Skeleton + Props]
[SVG renderer] --> [Style Kit]
@enduml
```

Pattern: plan -> layout -> lint -> render. LLM only produces the plan.
