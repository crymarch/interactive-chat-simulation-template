# Quick Scenario Reference Card

## Copy-Paste Template for New Scenarios

```javascript
{
    "id": "your_scenario_id",
    "title": "Your Scenario Title",
    "use_case": "Product Area (e.g., OpenShift, Ansible, RHEL)",
    "description": "<strong>The Client:</strong> [Company type and size]<br><br><strong>The Situation:</strong> [Current challenge/pain point]<br><br><strong>Your Mission:</strong> [What learner needs to accomplish]",
    "startNode": "recap",
    "aiPersonality": "Brief customer persona (e.g., 'CTO - budget-conscious, risk-averse, focused on innovation')",
    "conversationPhases": [
        {
            "id": "discovery",
            "title": "Phase 1: Discovery & Rapport",
            "objective": "Build trust and understand the situation",
            "maxResponses": 5,
            "aiPrompt": "You are [role] at [company type]. [Current situation]. Be initially [personality trait] but [how they warm up]. Don't reveal everything at once. React positively to [good behaviors]. React negatively to [bad behaviors]. Keep responses 2-3 sentences max.",
            "successCriteria": ["Asked open-ended questions", "Showed empathy", "Avoided early pitching", "Built rapport"],
            "startingMessage": "Thanks for coming in today. [Context about their situation]..."
        },
        {
            "id": "technical_dive",
            "title": "Phase 2: Technical Deep Dive",
            "objective": "Understand current processes and technical environment",
            "maxResponses": 5,
            "aiPrompt": "Now more open after good rapport building. Discuss your current [processes/tools], complexity of [environment], concerns about [specific worries]. Be specific about your [technical context].",
            "successCriteria": ["Asked about current processes", "Explored scale/complexity", "Identified pain points", "Discussed team capabilities"],
            "startingMessage": "Since you seem to understand our challenges, let me tell you more about [current situation]..."
        },
        {
            "id": "solution_exploration", 
            "title": "Phase 3: Solution Exploration",
            "objective": "Present value proposition and benefits",
            "maxResponses": 5,
            "aiPrompt": "You're now more open but still skeptical. Challenge generic benefits - demand specific examples. Ask 'how' questions. Show interest in relevant use cases. Push back on irrelevant features.",
            "successCriteria": ["Presented specific benefits", "Used customer's language", "Gave relevant examples", "Connected features to pain points"],
            "startingMessage": "So you're saying this [solution] can help with [their problem]? How exactly does that work?"
        },
        {
            "id": "objection_handling",
            "title": "Phase 4: Objection Handling",
            "objective": "Address concerns and build confidence",
            "maxResponses": 5,
            "aiPrompt": "You're intrigued but have concerns about: [list specific objections]. Be realistic about your worries but show you're genuinely considering the solution.",
            "successCriteria": ["Addressed key objections", "Provided evidence/proof", "Discussed implementation", "Built confidence"],
            "startingMessage": "This sounds interesting, but I have some concerns about [specific worry]..."
        },
        {
            "id": "next_steps",
            "title": "Phase 5: Next Steps",
            "objective": "Secure commitment and create urgency",
            "maxResponses": 4,
            "aiPrompt": "You're now convinced but need practical next steps. Want to [see demo/involve team/build business case]. Be collaborative about timeline and [urgency factor].",
            "successCriteria": ["Secured specific next steps", "Identified stakeholders", "Discussed timeline", "Created urgency"],
            "startingMessage": "Okay, I'm starting to see how this could help. What would be the next step?"
        }
    ],
    "nodes": {
        "recap": {
            "text": "<strong>Recap of the situation:</strong><br><strong>Client:</strong> [Client name/type]<br><strong>Situation:</strong> [Brief situation summary]<br><strong>Key Persona:</strong> [Customer description]<br><strong>Your Goal:</strong> [Learning objective]",
            "choices": [
                { "text": "Continue to Pre-assessment", "next": "pre_assessment" }
            ]
        },
        "pre_assessment": {
            "text": "<strong>Pre-assessment</strong><br><br>[Setup scenario with 2-3 choices representing different approaches]",
            "choices": [
                { "text": "[Good approach]", "next": "ai_mode" },
                { "text": "[Risky approach]", "next": "coaching_node" },
                { "text": "[Bad approach]", "next": "failure_node" }
            ]
        },
        "coaching_node": {
            "text": "[Coaching feedback about the risky choice]",
            "aiCoaching": true,
            "choices": [
                { "text": "Try Again", "next": "pre_assessment" }
            ]
        },
        "failure_node": {
            "text": "[Explanation of why this approach fails]",
            "isFailure": true,
            "choices": [
                { "text": "Try Different Approach", "next": "pre_assessment" }
            ]
        },
        "ai_mode": {
            "text": "You've successfully navigated the opening. Now continue with the AI conversation.",
            "aiConversation": true,
            "choices": []
        }
    }
}
```

## Common AI Prompt Patterns

### Discovery Phase
```
You are the [ROLE] at [COMPANY_TYPE]. You're dealing with [CURRENT_CHALLENGE] but you're [PERSONALITY_TRAIT]. Be initially guarded but willing to open up if the sales rep shows genuine empathy and asks good discovery questions. Don't reveal everything at once - make them earn the information through good questioning.
```

### Technical Phase  
```
Now that rapport is established, you can be more technical. Discuss your current [PROCESSES], the complexity of your [ENVIRONMENT], and your concerns about [SPECIFIC_WORRIES]. Be specific about your [TECHNICAL_CONTEXT] and the [TIME/RESOURCES] needed for [UPCOMING_PROJECT].
```

### Solution Phase
```
You're now more open but still skeptical. The sales rep should be presenting solutions now. Challenge them on specifics - how does it actually [SOLVE_PROBLEM]? What about [CONCERN_1] and [CONCERN_2]? Push back on generic benefits and demand concrete examples relevant to [YOUR_INDUSTRY].
```

### Objection Phase
```
You're intrigued but have serious concerns about implementing [SOLUTION] in [YOUR_ENVIRONMENT]. Bring up objections about: [LIST_SPECIFIC_OBJECTIONS]. Be realistic about your concerns but show you're genuinely considering the solution.
```

### Next Steps Phase
```
You're now convinced this could work but need to be practical about next steps. You want to [NEXT_STEP_OPTIONS]. Be collaborative and discuss timeline - [URGENCY_FACTOR] could be a perfect opportunity.
```

## Success Criteria Examples

### Discovery Phase
- "Asked about business impact"
- "Showed empathy for team challenges"
- "Avoided blame language"
- "Asked open-ended questions"
- "Built rapport and trust"

### Technical Phase
- "Asked about current processes"
- "Inquired about team skills/training"
- "Discussed scale and complexity" 
- "Identified specific pain points"
- "Explored technical constraints"

### Solution Phase
- "Presented specific benefits"
- "Used customer's language/priorities"
- "Gave relevant industry examples"
- "Connected features to pain points"
- "Avoided generic feature dumps"

### Objection Phase
- "Addressed implementation risks"
- "Discussed training and support"
- "Talked about pilot approach"
- "Provided proof points/references"
- "Built confidence in vendor"

### Next Steps Phase
- "Secured demo commitment"
- "Identified key stakeholders"
- "Discussed timeline/urgency"
- "Established clear next steps"
- "Created sense of urgency"

## Industry-Specific Scenarios Ideas

### Healthcare
- **Client**: Regional hospital system
- **Situation**: HIPAA compliance challenges, patient data security
- **Persona**: CISO - security-focused, risk-averse, compliance-driven

### Financial Services  
- **Client**: Credit union or regional bank
- **Situation**: Digital transformation, regulatory compliance
- **Persona**: CTO - innovation-focused but constrained by regulations

### Manufacturing
- **Client**: Industrial manufacturer
- **Situation**: Operational efficiency, IoT/edge computing needs
- **Persona**: Operations Director - uptime-focused, cost-conscious

### Government
- **Client**: State/local government agency
- **Situation**: Budget constraints, security requirements
- **Persona**: IT Director - process-oriented, risk-averse, budget-limited

### Retail
- **Client**: Multi-location retailer
- **Situation**: E-commerce growth, inventory management
- **Persona**: VP Technology - customer-experience focused, growth-oriented
```
