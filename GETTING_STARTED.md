# Getting Started with Interactive Chat Simulations

## 5-Minute Quick Start

### Step 1: Open the Template
1. Navigate to the `interactive-chat-simulation-template` folder
2. Double-click `index.html` to open it in your web browser
3. You'll see the configuration interface

### Step 2: Configure AI Connection
1. **Endpoint URL**: Enter your AI service endpoint
   - OpenAI: `https://api.openai.com/v1/chat/completions`
   - Red Hat AI: Your specific endpoint URL
   - Other services: Check their documentation

2. **API Key**: Enter your API key for the AI service

3. **Model Name**: Specify the model to use
   - OpenAI: `gpt-3.5-turbo` or `gpt-4`
   - Red Hat Granite: `granite-3-3-8b-instruct`
   - Others: Check service documentation

4. Click **"Test AI Connection"** to verify everything works

### Step 3: Try the Demo
1. Click **"Use Demo Scenario"** to load the built-in customer service example
2. Review the scenario overview and learning objectives
3. Click **"Start Simulation"** to begin
4. Follow the conversation phases and see how the system works

### Step 4: Load Custom Scenarios
1. Click **"Scenario Config File"** and select one of the JSON files from `example_scenarios/`:
   - `sales_training.json` - Enterprise software sales
   - `technical_troubleshooting.json` - Network diagnostics
   - `customer_service.json` - Billing dispute resolution

2. Click **"Load Scenario"** to import it
3. Start the simulation and experience different training types

## Creating Your First Custom Scenario

### Option 1: Modify an Existing Example
1. Open one of the JSON files from `example_scenarios/` in a text editor
2. Change the title, description, and objectives to match your needs
3. Modify the AI prompts in each phase for your specific context
4. Update the success criteria and starting messages
5. Save with a new filename and load it in the template

### Option 2: Use the Quick Reference
1. Open `docs/Quick_Scenario_Reference.md`
2. Copy the template structure
3. Fill in your specific content following the examples
4. Save as a JSON file and load it in the template

## Understanding the Simulation Flow

### Phase-Based Learning
Each simulation consists of 3-5 phases:
1. **Phase 1**: Usually rapport building or problem identification
2. **Phase 2**: Deep dive into details or technical aspects  
3. **Phase 3**: Solution presentation or diagnosis
4. **Phase 4**: Objection handling or implementation
5. **Phase 5**: Next steps and commitment

### Response Limits
- Each phase limits responses (typically 3-5 exchanges)
- This keeps conversations focused and prevents endless loops
- Learners must accomplish objectives within the limit

### AI Analysis
- After each phase, AI analyzes the learner's performance
- Provides grades (A-F) and specific feedback
- Offers suggestions for improvement
- Final comprehensive analysis at the end

## Tips for Success

### Writing Good AI Prompts
- Be specific about the AI character's role and personality
- Include context about the situation and background
- Specify how the AI should respond to different approaches
- Include response length guidance (e.g., "2-3 sentences max")

### Setting Success Criteria
- Focus on observable behaviors, not just knowledge
- Make criteria specific and measurable
- Align with real-world skills and objectives
- Include 3-5 criteria per phase for balanced assessment

### Testing Your Scenarios
- Always test with your target AI model before deployment
- Try different conversation approaches to verify AI consistency
- Ensure the AI responds appropriately to both good and poor techniques
- Adjust prompts based on actual AI behavior

## Common Use Cases

### Sales Training
- Practice discovery conversations
- Handle objections professionally
- Present solutions effectively
- Secure commitments and next steps

### Technical Support
- Systematic troubleshooting methodology
- Customer communication skills
- Problem diagnosis and resolution
- Documentation and follow-up

### Customer Service
- De-escalation techniques
- Active listening and empathy
- Problem-solving and resolution
- Professional communication

### Medical Training
- Patient interview skills
- Symptom assessment
- Bedside manner and communication
- Clinical reasoning practice

## Next Steps

1. **Start with Examples**: Try all the provided scenarios to understand the system
2. **Create Simple Scenarios**: Begin with basic 3-phase conversations
3. **Iterate and Improve**: Test, gather feedback, and refine your scenarios
4. **Build Libraries**: Create collections of scenarios for specific skills or domains
5. **Share and Collaborate**: Exchange scenarios with colleagues for broader impact

## Need Help?

- **Quick Questions**: Check `docs/Quick_Scenario_Reference.md`
- **Detailed Guidance**: Review `docs/Interactive_Chat_Simulation_Guide.md`
- **Examples**: Study the JSON files in `example_scenarios/`
- **Troubleshooting**: See the main README.md for common issues

Ready to create engaging, interactive learning experiences? Start with the demo and work your way up to custom scenarios!
