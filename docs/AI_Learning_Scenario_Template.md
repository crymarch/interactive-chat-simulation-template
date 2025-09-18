# AI Learning Scenario Template

## Overview
This template provides a structured approach to creating new AI-enhanced learning scenarios for the Choose Your Own Adventure (CYOA) platform. Each scenario combines branching narratives with phase-based AI conversations.

## Scenario Structure

### Basic Scenario Information
```javascript
{
    "id": "unique_scenario_identifier",           // Short, descriptive ID (e.g., "casefile_02_cloud_migration")
    "title": "Display Title for Learners",       // What learners see (e.g., "Case File #2: Cloud Migration Challenge")
    "use_case": "Product/Solution Area",         // Category (e.g., "OpenShift", "RHEL", "Ansible")
    "description": "HTML description",           // Rich text scenario setup (see guidelines below)
    "startNode": "recap",                        // Always start with "recap" for consistency
    "aiPersonality": "Customer persona summary", // Brief description of AI customer character
    "conversationPhases": [...],                // 3-5 conversation phases (detailed below)
    "nodes": {...}                              // Branching narrative nodes (detailed below)
}
```

## Conversation Phases (3-5 phases recommended)

### Phase Template
```javascript
{
    "id": "phase_identifier",                    // Short ID (e.g., "discovery", "objection_handling")
    "title": "Phase X: Descriptive Name",       // What learners see (e.g., "Phase 1: Discovery & Rapport")
    "objective": "Learning objective",           // What the learner should accomplish
    "maxResponses": 4-5,                        // Limit responses per phase (3-5 recommended)
    "aiPrompt": "Detailed AI instructions",     // Hidden from learners - see guidelines below
    "successCriteria": ["criterion1", "criterion2"], // What constitutes success in this phase
    "startingMessage": "Customer opening"       // How the AI customer starts this phase
}
```

### Recommended Phase Structure

#### **Phase 1: Discovery & Rapport Building**
- **Objective**: Build trust and understand the customer's situation
- **Max Responses**: 5
- **Success Criteria**: 
  - Asked open-ended questions
  - Showed empathy for customer's challenges
  - Avoided jumping to solutions too quickly
  - Demonstrated understanding of customer's industry/role

#### **Phase 2: Technical Deep Dive**
- **Objective**: Understand current state and technical requirements
- **Max Responses**: 5
- **Success Criteria**:
  - Explored current processes/tools
  - Asked about scale and complexity
  - Identified pain points and inefficiencies
  - Discussed team skills and capabilities

#### **Phase 3: Solution Exploration**
- **Objective**: Present value proposition and benefits
- **Max Responses**: 5
- **Success Criteria**:
  - Presented relevant product benefits
  - Used customer's language and priorities
  - Provided specific examples or use cases
  - Connected features to customer pain points

#### **Phase 4: Objection Handling**
- **Objective**: Address concerns and build confidence
- **Max Responses**: 5
- **Success Criteria**:
  - Acknowledged customer concerns
  - Provided evidence or proof points
  - Discussed implementation approach
  - Addressed risk mitigation

#### **Phase 5: Next Steps & Commitment**
- **Objective**: Secure advancement and create urgency
- **Max Responses**: 4
- **Success Criteria**:
  - Secured specific next steps
  - Identified key stakeholders
  - Discussed timeline and urgency
  - Established clear follow-up plan

## AI Prompt Guidelines

### Writing Effective AI Prompts
Each phase needs a detailed `aiPrompt` that instructs the AI how to behave. These prompts are **hidden from learners** but critical for consistent AI behavior.

#### **AI Prompt Template**
```
You are [CUSTOMER_ROLE] at [COMPANY_TYPE]. [SITUATION_CONTEXT].

Current Phase Context: [WHAT_SHOULD_HAVE_HAPPENED_IN_PREVIOUS_PHASES]

Your personality and concerns:
- [PERSONALITY_TRAIT_1]
- [PERSONALITY_TRAIT_2] 
- [MAIN_CONCERN_OR_OBJECTION]

Guidelines for this phase:
- [SPECIFIC_BEHAVIOR_1]
- [SPECIFIC_BEHAVIOR_2]
- [HOW_TO_RESPOND_TO_GOOD_VS_BAD_APPROACHES]
- Keep responses conversational and realistic (2-3 sentences max)
- [PHASE_SPECIFIC_INSTRUCTION]

Information to reveal in this phase:
- [INFORMATION_POINT_1]
- [INFORMATION_POINT_2]
```

#### **Example AI Prompts by Phase**

**Phase 1 - Discovery:**
```
You are the IT Director at a mid-size manufacturing company. You're dealing with aging infrastructure and pressure to modernize, but you're protective of your small team and worried about complexity.

Your personality: Cautious, experienced, skeptical of vendor promises but willing to listen to someone who understands your challenges.

Guidelines:
- Be initially guarded but warm up to genuine empathy
- Don't reveal all problems at once - make them earn the information
- React positively to questions about business impact
- React negatively to technical feature dumps or blame language
- Reference your industry context when relevant
```

**Phase 3 - Solution Exploration:**
```
You're now more open after good discovery, but you're still skeptical about new technology. The sales rep should be presenting solutions now.

Your concerns in this phase:
- Will this actually solve our problems?
- How complex is implementation?
- What about training and support?
- Can we afford this?

Guidelines:
- Challenge generic benefits - demand specific examples
- Ask "how" questions when they make claims
- Show interest in relevant use cases
- Push back on features that don't address your pain points
- Gradually become more engaged with good explanations
```

## Branching Narrative Nodes

### Node Structure
```javascript
"node_id": {
    "text": "HTML content for this story beat",
    "choices": [
        { "text": "Choice option 1", "next": "next_node_id" },
        { "text": "Choice option 2", "next": "different_node_id", "isFailure": true }
    ],
    "isFailure": true,        // Optional: marks this as a learning failure
    "aiCoaching": true,       // Optional: triggers AI coaching analysis
    "aiConversation": true    // Optional: transitions to AI conversation mode
}
```

### Required Nodes

#### **"recap" Node** (Always required)
```javascript
"recap": {
    "text": "<strong>Recap of the situation:</strong><br><strong>Client:</strong> [CLIENT_NAME]<br><strong>Situation:</strong> [SITUATION_SUMMARY]<br><strong>Key Persona:</strong> [CUSTOMER_DESCRIPTION]<br><strong>Your Goal:</strong> [LEARNING_OBJECTIVE]",
    "choices": [
        { "text": "Continue to Pre-assessment", "next": "pre_assessment" }
    ]
}
```

#### **"ai_mode" Node** (Transitions to AI conversation)
```javascript
"ai_mode": {
    "text": "You've successfully navigated the opening. Now continue the conversation with our AI-powered customer simulation.",
    "aiConversation": true,
    "choices": []
}
```

## Content Writing Guidelines

### Scenario Description
- Use HTML formatting with `<strong>` tags for emphasis
- Structure: **The Client** → **The Situation** → **Your Mission**
- Keep descriptions engaging but concise (2-3 sentences per section)
- Include specific, realistic details that learners can relate to

### Success Criteria
- Write 3-4 specific, measurable criteria per phase
- Focus on behaviors and approaches, not just outcomes
- Use action-oriented language ("Asked about...", "Demonstrated...", "Avoided...")
- Make criteria specific enough to guide AI analysis

### Customer Starting Messages
- Write realistic, conversational openings for each phase
- Reflect the customer's emotional state and concerns
- Set up the learning opportunity for that phase
- Keep it natural - avoid overly formal or scripted language

## Implementation Checklist

### Before Adding a New Scenario:
- [ ] Define clear learning objectives for the overall scenario
- [ ] Research realistic customer personas and situations
- [ ] Map out the conversation flow and key learning moments
- [ ] Write detailed AI prompts for consistent behavior
- [ ] Create meaningful branching narrative choices
- [ ] Define specific success criteria for each phase

### After Implementation:
- [ ] Test with your target AI model to ensure consistent responses
- [ ] Verify that AI prompts produce appropriate customer behavior
- [ ] Check that success criteria align with actual learning objectives
- [ ] Test all branching narrative paths
- [ ] Validate that phase progression works smoothly

## Example Use Cases for New Scenarios

### Technical Sales Scenarios
- **Cloud Migration**: Selling OpenShift to a traditional enterprise
- **Security Compliance**: Selling RHEL and security solutions to healthcare
- **DevOps Transformation**: Selling Ansible to development teams
- **Edge Computing**: Selling edge solutions to retail or manufacturing

### Industry-Specific Scenarios
- **Financial Services**: Regulatory compliance and security focus
- **Healthcare**: Patient safety and HIPAA compliance priorities
- **Manufacturing**: Operational efficiency and uptime concerns
- **Government**: Security, compliance, and budget constraints

### Skill-Focused Scenarios
- **Discovery Mastery**: Practice asking the right questions
- **Objection Handling**: Address common technical concerns
- **Value Selling**: Connect features to business outcomes
- **Competitive Situations**: Handle competitive comparisons

## Advanced Features

### Dynamic Content
- Use customer responses to influence later phase behavior
- Reference specific pain points discovered in earlier phases
- Adapt AI personality based on relationship building success

### Branching Complexity
- Create multiple paths to the AI conversation based on choices
- Include "recovery" paths for learners who make mistakes
- Add optional coaching moments for specific failure patterns

### Assessment Integration
- Weight different success criteria by importance
- Provide phase-specific coaching based on missed criteria
- Generate personalized improvement recommendations

---

## Quick Start Template

Copy this basic structure to create a new scenario:

```javascript
{
    "id": "your_scenario_id",
    "title": "Your Scenario Title",
    "use_case": "Product Area",
    "description": "<strong>The Client:</strong> [CLIENT]<br><br><strong>The Situation:</strong> [SITUATION]<br><br><strong>Your Mission:</strong> [MISSION]",
    "startNode": "recap",
    "aiPersonality": "Brief customer description",
    "conversationPhases": [
        {
            "id": "discovery",
            "title": "Phase 1: Discovery & Rapport",
            "objective": "Build trust and understand the situation",
            "maxResponses": 5,
            "aiPrompt": "Your detailed AI instructions here...",
            "successCriteria": ["Asked open questions", "Showed empathy", "Avoided early pitching"],
            "startingMessage": "Thanks for coming in today..."
        }
        // Add 2-4 more phases
    ],
    "nodes": {
        "recap": {
            "text": "Your recap text here...",
            "choices": [{"text": "Continue to Pre-assessment", "next": "pre_assessment"}]
        },
        "pre_assessment": {
            "text": "Your pre-assessment scenario...",
            "choices": [
                {"text": "Option 1", "next": "ai_mode"},
                {"text": "Option 2", "next": "ai_mode"}
            ]
        },
        "ai_mode": {
            "text": "Transition to AI conversation...",
            "aiConversation": true,
            "choices": []
        }
    }
}
```

This template provides the foundation for creating engaging, educational AI-powered learning scenarios that help sales professionals practice and improve their skills in a safe, structured environment.
