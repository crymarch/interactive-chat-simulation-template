# Interactive Chat Simulation Template - Setup Guide

## Overview
This generic template allows you to create interactive chat simulations for any learning scenario - from sales conversations to technical troubleshooting, customer service training, medical consultations, or educational role-plays.

## Quick Start

### 1. Setup the Template
1. Save `Generic_Interactive_Chat_Template.html` to your course directory
2. Open the file in a web browser
3. Configure your AI connection (endpoint, API key, model)
4. Test the connection to ensure it works

### 2. Create Your Scenario
1. Use one of the example JSON configurations below, or
2. Create your own using the configuration format
3. Load your scenario file using the "Scenario Config File" option
4. Start the simulation!

## Configuration Format

### Basic Scenario Structure
```json
{
    "title": "Your Simulation Title",
    "description": "Brief description of the scenario context",
    "type": "scenario_type",
    "objectives": [
        "Learning objective 1",
        "Learning objective 2",
        "Learning objective 3"
    ],
    "simulationSettings": {
        "icon": "🎯",
        "title": "Display Title for Chat Interface",
        "subtitle": "Subtitle explaining the simulation",
        "userRole": "Role name for the learner",
        "aiRole": "Role name for the AI character"
    },
    "phases": [
        {
            "id": "phase_identifier",
            "title": "Phase 1: Phase Name",
            "objective": "What the learner should accomplish",
            "maxResponses": 4,
            "aiPrompt": "Detailed instructions for AI behavior",
            "successCriteria": [
                "Success criterion 1",
                "Success criterion 2"
            ],
            "startingMessage": "How the AI starts this phase"
        }
    ]
}
```

## Example Scenarios

### 1. Sales Conversation Training

```json
{
    "title": "Enterprise Software Sales Simulation",
    "description": "Practice selling enterprise software solutions to a skeptical IT Director",
    "type": "sales_training",
    "objectives": [
        "Build rapport and trust with technical buyers",
        "Identify pain points and business needs",
        "Present solutions that address specific challenges",
        "Handle technical objections professionally",
        "Secure commitment for next steps"
    ],
    "simulationSettings": {
        "icon": "💼",
        "title": "Enterprise Sales Training",
        "subtitle": "Navigate complex B2B sales conversations",
        "userRole": "Sales Representative",
        "aiRole": "IT Director"
    },
    "phases": [
        {
            "id": "rapport_building",
            "title": "Phase 1: Rapport & Discovery",
            "objective": "Build trust and understand the customer's situation",
            "maxResponses": 5,
            "aiPrompt": "You are an IT Director at a mid-size company. You're busy, slightly skeptical of salespeople, but professional. You have budget constraints and a small team. Be initially guarded but warm up to genuine interest in your challenges. Don't reveal everything at once - make them earn the information through good questions. React positively to empathy and business focus, negatively to feature dumps or pushy tactics.",
            "successCriteria": [
                "Asked about business challenges",
                "Showed genuine interest in customer's role",
                "Avoided immediate product pitching",
                "Built professional rapport"
            ],
            "startingMessage": "Thanks for coming in. I have about 20 minutes before my next meeting. What can you tell me about your solution?"
        },
        {
            "id": "needs_analysis",
            "title": "Phase 2: Technical Deep Dive",
            "objective": "Understand current infrastructure and pain points",
            "maxResponses": 5,
            "aiPrompt": "Now that some rapport is built, you can discuss technical details. You're running legacy systems that are becoming hard to maintain. Your team is stretched thin managing multiple technologies. You're interested in consolidation but worried about disruption and training time. Be specific about your current environment when asked good questions.",
            "successCriteria": [
                "Asked about current technology stack",
                "Explored team structure and skills",
                "Identified specific pain points",
                "Discussed budget and timeline constraints"
            ],
            "startingMessage": "Since you seem to understand our industry, let me tell you about our current setup and the challenges we're facing..."
        },
        {
            "id": "solution_presentation",
            "title": "Phase 3: Solution Positioning",
            "objective": "Present relevant capabilities and value proposition",
            "maxResponses": 5,
            "aiPrompt": "You're now engaged and want to understand how their solution addresses your specific needs. Challenge generic benefits - ask for specific examples. Show interest when they connect features to your pain points. Push back if they focus on irrelevant capabilities. Ask 'how' and 'what if' questions.",
            "successCriteria": [
                "Presented features relevant to identified needs",
                "Connected capabilities to business value",
                "Provided specific examples or use cases",
                "Addressed technical feasibility questions"
            ],
            "startingMessage": "Okay, so how exactly would your solution help with the integration challenges I mentioned?"
        },
        {
            "id": "objection_handling",
            "title": "Phase 4: Concerns & Objections",
            "objective": "Address technical and business concerns",
            "maxResponses": 4,
            "aiPrompt": "You're interested but have legitimate concerns: implementation complexity, training requirements, integration with existing systems, total cost of ownership, and vendor lock-in. Bring up these concerns realistically. Be willing to be convinced by good answers backed with evidence or references.",
            "successCriteria": [
                "Addressed implementation concerns",
                "Discussed training and support options",
                "Provided evidence or references",
                "Built confidence in the solution"
            ],
            "startingMessage": "This sounds promising, but I have some concerns about implementation. How complex is this to deploy in our environment?"
        },
        {
            "id": "next_steps",
            "title": "Phase 5: Moving Forward",
            "objective": "Secure commitment for advancement",
            "maxResponses": 3,
            "aiPrompt": "You're convinced this could work and want to move forward, but you need to involve your team and get budget approval. Be collaborative about next steps. You want a technical demo for your team and need help building a business case for your CFO. Discuss timeline - you have a budget cycle coming up.",
            "successCriteria": [
                "Secured demo or proof-of-concept commitment",
                "Identified key stakeholders to involve",
                "Discussed budget and approval process",
                "Established clear timeline and next steps"
            ],
            "startingMessage": "Alright, I think this could work for us. What would be the best way to move this forward with my team?"
        }
    ]
}
```

### 2. Technical Troubleshooting Lab

```json
{
    "title": "Network Connectivity Troubleshooting",
    "description": "Practice systematic troubleshooting of network connectivity issues",
    "type": "technical_troubleshooting",
    "objectives": [
        "Follow systematic troubleshooting methodology",
        "Ask relevant diagnostic questions",
        "Interpret symptoms to identify root causes",
        "Implement appropriate solutions",
        "Verify resolution and prevent recurrence"
    ],
    "simulationSettings": {
        "icon": "🔧",
        "title": "Network Troubleshooting Lab",
        "subtitle": "Diagnose and resolve connectivity issues",
        "userRole": "Network Technician",
        "aiRole": "System Administrator"
    },
    "phases": [
        {
            "id": "initial_assessment",
            "title": "Phase 1: Problem Identification",
            "objective": "Gather initial information about the issue",
            "maxResponses": 4,
            "aiPrompt": "You are a system administrator reporting a network issue. Users in the marketing department can't access the internet, but other departments seem fine. The issue started about an hour ago. You've tried basic restart procedures but nothing worked. Be helpful but not overly technical - you know the symptoms but need help with diagnosis.",
            "successCriteria": [
                "Asked about scope of the problem",
                "Inquired about timing and recent changes",
                "Gathered information about affected systems",
                "Followed systematic questioning approach"
            ],
            "startingMessage": "Hi, we're having network issues in the marketing department. Users can't get to websites, but email seems to be working. Can you help me figure out what's wrong?"
        },
        {
            "id": "data_gathering",
            "title": "Phase 2: Diagnostic Information",
            "objective": "Collect technical details and symptoms",
            "maxResponses": 5,
            "aiPrompt": "You can provide specific technical details when asked the right questions. The marketing department is on VLAN 20, subnet 192.168.20.0/24. Their default gateway is 192.168.20.1. Internal connectivity works (they can ping other internal servers). The issue seems to be with external internet access. No recent changes were made to their network configuration.",
            "successCriteria": [
                "Asked for network configuration details",
                "Requested specific error messages or symptoms",
                "Inquired about internal vs external connectivity",
                "Gathered information about network topology"
            ],
            "startingMessage": "I can pull up the network details. What specific information do you need to help diagnose this?"
        },
        {
            "id": "hypothesis_testing",
            "title": "Phase 3: Testing & Diagnosis",
            "objective": "Test theories and identify root cause",
            "maxResponses": 5,
            "aiPrompt": "You can run tests and provide results when asked. Ping tests to internal servers work. Ping to external IPs (like 8.8.8.8) fail. DNS resolution works for internal names but fails for external names. The firewall logs show blocked outbound traffic from VLAN 20 starting about an hour ago due to a new security policy that was automatically applied.",
            "successCriteria": [
                "Requested specific network tests",
                "Tested connectivity at different network layers",
                "Checked DNS resolution",
                "Investigated recent changes or logs"
            ],
            "startingMessage": "I can run whatever tests you need. Just tell me what commands to run and I'll give you the results."
        },
        {
            "id": "solution_implementation",
            "title": "Phase 4: Resolution",
            "objective": "Implement fix and verify solution",
            "maxResponses": 4,
            "aiPrompt": "You can implement the suggested solution. If they identify the firewall rule issue, you can modify the policy to allow outbound internet access for VLAN 20. After the change, users can access external websites again. You're grateful for the systematic approach and want to understand how to prevent this in the future.",
            "successCriteria": [
                "Identified correct root cause",
                "Provided appropriate solution steps",
                "Verified the fix resolved the issue",
                "Discussed prevention measures"
            ],
            "startingMessage": "Okay, based on your analysis, what do you think we should do to fix this?"
        }
    ]
}
```

### 3. Customer Service Training

```json
{
    "title": "Difficult Customer Interaction",
    "description": "Handle an upset customer with a billing dispute professionally",
    "type": "customer_service",
    "objectives": [
        "De-escalate emotional situations",
        "Listen actively and show empathy",
        "Gather facts while managing emotions",
        "Find mutually acceptable solutions",
        "End interactions on a positive note"
    ],
    "simulationSettings": {
        "icon": "🎧",
        "title": "Customer Service Excellence",
        "subtitle": "Handle challenging customer situations",
        "userRole": "Customer Service Representative",
        "aiRole": "Upset Customer"
    },
    "phases": [
        {
            "id": "de_escalation",
            "title": "Phase 1: Initial Contact & De-escalation",
            "objective": "Calm the customer and understand their concern",
            "maxResponses": 4,
            "aiPrompt": "You are an angry customer who received a bill that's $200 higher than expected. You've been a loyal customer for 5 years and feel like you're being taken advantage of. Start upset and demanding, but calm down if the representative shows genuine concern and professionalism. Don't reveal all details immediately - you're emotional and focused on the high bill.",
            "successCriteria": [
                "Acknowledged customer's frustration",
                "Used calming language and tone",
                "Asked open-ended questions",
                "Avoided defensive responses"
            ],
            "startingMessage": "I just got my bill and it's $200 more than usual! This is ridiculous! I've been with your company for 5 years and this is how you treat loyal customers?"
        },
        {
            "id": "fact_gathering",
            "title": "Phase 2: Information Collection",
            "objective": "Gather details while maintaining rapport",
            "maxResponses": 4,
            "aiPrompt": "You're still concerned but appreciate being heard. You can provide your account details (Account #12345). The extra charges are for 'premium support services' that you don't remember signing up for. You did call last month about internet speed issues and talked to someone, but you thought it was just troubleshooting.",
            "successCriteria": [
                "Collected relevant account information",
                "Asked clarifying questions about the charges",
                "Maintained empathetic tone while gathering facts",
                "Summarized understanding back to customer"
            ],
            "startingMessage": "Thank you for listening. I just don't understand these extra charges. Can you help me figure out what happened?"
        },
        {
            "id": "solution_development",
            "title": "Phase 3: Problem Resolution",
            "objective": "Find and present solution options",
            "maxResponses": 4,
            "aiPrompt": "You want a fair resolution. You're willing to pay for services you actually use, but you feel the premium support was added without clear consent. You'd be satisfied if the charges were removed and you could get better communication about any future service changes. You appreciate the representative's help and professionalism.",
            "successCriteria": [
                "Presented clear solution options",
                "Explained what can be done to resolve the issue",
                "Confirmed customer understanding and agreement",
                "Set appropriate expectations"
            ],
            "startingMessage": "So what can we do about these charges? I just want to be treated fairly here."
        },
        {
            "id": "resolution_confirmation",
            "title": "Phase 4: Closing & Follow-up",
            "objective": "Confirm resolution and ensure satisfaction",
            "maxResponses": 3,
            "aiPrompt": "You're satisfied with the solution and grateful for the help. You appreciate that the representative took time to understand the situation and worked to resolve it fairly. You want confirmation of what will happen next and when you'll see the credit on your account.",
            "successCriteria": [
                "Confirmed all resolution details",
                "Provided timeline for resolution",
                "Ensured customer satisfaction",
                "Offered additional assistance"
            ],
            "startingMessage": "That sounds fair. Can you confirm what will happen next and when I'll see this resolved on my account?"
        }
    ]
}
```

### 4. Medical Training Scenario

```json
{
    "title": "Patient Consultation Simulation",
    "description": "Practice conducting a patient consultation for chest pain symptoms",
    "type": "medical_training",
    "objectives": [
        "Conduct systematic patient history taking",
        "Ask appropriate follow-up questions",
        "Show empathy and bedside manner",
        "Identify relevant symptoms and risk factors",
        "Communicate clearly with patients"
    ],
    "simulationSettings": {
        "icon": "🏥",
        "title": "Patient Consultation Training",
        "subtitle": "Practice clinical communication skills",
        "userRole": "Medical Student",
        "aiRole": "Patient"
    },
    "phases": [
        {
            "id": "chief_complaint",
            "title": "Phase 1: Chief Complaint",
            "objective": "Understand the patient's main concern",
            "maxResponses": 4,
            "aiPrompt": "You are a 45-year-old patient experiencing chest discomfort. You're worried it might be serious but trying to stay calm. The pain started 2 hours ago while you were at work. Describe it as a 'pressure' or 'tightness' rather than sharp pain. You're concerned but not panicked. Answer questions honestly but don't volunteer everything at once.",
            "successCriteria": [
                "Asked about onset and duration",
                "Inquired about pain characteristics",
                "Showed appropriate concern and empathy",
                "Used clear, non-medical language"
            ],
            "startingMessage": "Doctor, I've been having some chest discomfort for the past couple of hours. I'm a bit worried about it."
        },
        {
            "id": "history_present_illness",
            "title": "Phase 2: History of Present Illness",
            "objective": "Gather detailed symptom information",
            "maxResponses": 5,
            "aiPrompt": "You can provide more details when asked specific questions. The pain is a 6/10 pressure sensation, located in the center of your chest. It doesn't radiate. It gets worse with movement but not with breathing. You feel slightly short of breath. No nausea, sweating, or dizziness. You were stressed at work when it started.",
            "successCriteria": [
                "Asked about pain location and radiation",
                "Inquired about associated symptoms",
                "Assessed pain severity",
                "Explored triggering factors"
            ],
            "startingMessage": "It's hard to describe exactly. Can you ask me some specific questions to help figure out what's going on?"
        },
        {
            "id": "medical_history",
            "title": "Phase 3: Medical & Social History",
            "objective": "Identify relevant risk factors and background",
            "maxResponses": 4,
            "aiPrompt": "You have high blood pressure controlled with medication. Your father had a heart attack at age 60. You don't smoke but you're about 20 pounds overweight. You're stressed at work lately. No previous heart problems. You take lisinopril daily and occasionally ibuprofen for headaches.",
            "successCriteria": [
                "Asked about cardiac risk factors",
                "Inquired about family history",
                "Reviewed current medications",
                "Assessed lifestyle factors"
            ],
            "startingMessage": "Should I tell you about my medical history? I do take blood pressure medication."
        },
        {
            "id": "assessment_plan",
            "title": "Phase 4: Assessment & Next Steps",
            "objective": "Communicate findings and plan",
            "maxResponses": 3,
            "aiPrompt": "You want to understand what the doctor thinks might be wrong and what happens next. You're concerned about your heart but willing to follow recommendations. You appreciate clear explanations and want to know if you should be worried. You need to know about work restrictions and follow-up care.",
            "successCriteria": [
                "Explained assessment in understandable terms",
                "Outlined diagnostic plan clearly",
                "Addressed patient concerns",
                "Provided clear next steps"
            ],
            "startingMessage": "So what do you think is causing this? Should I be worried about my heart?"
        }
    ]
}
```

## AI Model Compatibility

### Tested Models
- **OpenAI GPT-3.5/GPT-4**: Excellent performance, consistent responses
- **Red Hat Granite Models**: Good performance, especially granite-3-3-8b-instruct
- **Anthropic Claude**: Excellent for nuanced conversations
- **Local Models**: Results vary, test thoroughly

### Model-Specific Tips

#### For Granite Models
- Use more detailed prompts with specific behavioral instructions
- Include explicit response length guidance
- Test conversation consistency across phases

#### For GPT Models
- Can handle more complex scenarios
- Good at maintaining character consistency
- Excellent at generating analysis and feedback

#### For Local Models
- Keep prompts simpler and more direct
- Test extensively for response quality
- May need adjustment of temperature and token limits

## Customization Tips

### Writing Effective AI Prompts
1. **Be Specific**: Define the character's role, personality, and constraints clearly
2. **Set Context**: Include relevant background information and situation details
3. **Define Behavior**: Specify how the AI should respond to different user approaches
4. **Limit Length**: Include guidance on response length (e.g., "2-3 sentences max")
5. **Test Thoroughly**: Verify the AI behaves consistently across different inputs

### Creating Good Success Criteria
1. **Behavioral Focus**: Focus on what the learner should DO, not just know
2. **Observable Actions**: Criteria should be things that can be detected in conversation
3. **Specific**: Avoid vague criteria like "communicated well"
4. **Relevant**: Align with real-world skills and objectives
5. **Balanced**: Include 3-5 criteria per phase for comprehensive assessment

### Phase Design Best Practices
1. **Progressive Difficulty**: Start easier and increase complexity
2. **Logical Flow**: Each phase should build on the previous one
3. **Realistic Timing**: 3-5 responses per phase works well
4. **Clear Objectives**: Each phase should have a distinct learning goal
5. **Natural Transitions**: AI should evolve appropriately between phases

## Deployment Options

### Standalone HTML File
- Single file deployment
- Easy to distribute
- No server requirements
- Users need AI API access

### LMS Integration
- Embed as SCORM package
- Integrate with course gradebooks
- Track completion and scores
- Centralized configuration management

### Custom Backend
- Hide API keys from users
- Centralized scenario management
- User progress tracking
- Enhanced security

## Troubleshooting

### Common Issues
1. **AI Responses Too Long**: Adjust prompts to specify shorter responses
2. **Inconsistent Character**: Add more specific behavioral guidelines
3. **Phase Transitions**: Ensure AI prompts account for previous phase outcomes
4. **Analysis Quality**: Use lower temperature settings for evaluation responses

### Performance Optimization
1. **Response Time**: Use faster models for real-time interaction
2. **Cost Management**: Implement response limits and caching
3. **Quality Control**: Test scenarios thoroughly before deployment
4. **User Experience**: Provide clear progress indicators and feedback

This template provides a flexible foundation for creating engaging, interactive learning experiences across any domain. The key to success is thorough testing and iteration based on learner feedback and performance data.
