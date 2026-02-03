flowchart TD
    Start([Voice Memo on iPhone]) --> Otter[Otter.ai App<br/>Transcribes Audio]
    Otter --> Zapier[Zapier Automation]
    Zapier --> RawDB[(Raw Transcripts DB<br/>Status: New)]
    
    RawDB --> Process{Claude Code<br/>Processing Session}
    
    Process -->|Outline & Route| Ideas[(Ideas Backlog DB)]
    Process -->|Outline & Route| Thoughts[(Thoughts & Quotes DB)]
    Process -->|Outline & Route| Work[(Work Tasks DB)]
    
    Process --> MarkProcessed[Update Raw Transcript<br/>Status: Processed]
    
    Ideas --> IdeasProcess[Claude Code:<br/>Define End State<br/>Define Next Steps<br/>Set Priority]
    IdeasProcess --> IdeasReady[Status: Ready]
    IdeasReady --> IdeasActive[Status: Active]
    IdeasActive --> IdeasComplete[Status: Completed]
    
    Thoughts --> ThoughtsReview[Review & Add Notes<br/>Tag Topics<br/>Link to Ideas]
    
    Work --> WorkProcess[Claude Code:<br/>Generate Task ID<br/>Draft Email]
    WorkProcess --> Email[Email to Work Address<br/>with Task ID + Details]
    Email --> WorkSystems[Work Ecosystem<br/>Jira/Salesforce/etc]
    Work --> WorkSent[Status: Sent to Work]
    
    WorkSystems --> EmailBack[Email Response<br/>Task ID + Status Update]
    EmailBack --> WorkUpdate[Claude Code:<br/>Parse Email<br/>Update Status & Notes]
    WorkUpdate --> WorkProgress[Status: In Progress]
    WorkProgress --> WorkComplete[Status: Completed]
    
    style Start fill:#e1f5ff
    style Otter fill:#fff4e1
    style Zapier fill:#ffe1f5
    style RawDB fill:#f0f0f0
    style Process fill:#d4edda
    style Ideas fill:#cce5ff
    style Thoughts fill:#e7d4f5
    style Work fill:#fff3cd
    style IdeasComplete fill:#90ee90
    style WorkComplete fill:#90ee90
