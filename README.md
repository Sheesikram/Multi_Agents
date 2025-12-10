# Multi-Agent AI System with Supervisor Pattern

A supervised multi-agent system built with LangGraph that coordinates specialized AI agents to complete complex research and analysis tasks. The system uses a supervisor pattern where a central supervisor agent manages and coordinates three specialized worker agents.

## 🏗️ Architecture

The system implements a **supervisor pattern** with the following structure:

```
Supervisor Agent (Coordinates)
    ├── Researcher Agent (Gathers information)
    ├── Analyst Agent (Analyzes data)
    └── Writer Agent (Creates reports)
```
<img width="784" height="412" alt="image" src="https://github.com/user-attachments/assets/2794e96c-ab12-471a-b059-eb8de8f48685" />

### Components

1. **Supervisor Agent**: Central coordinator that decides which agent should work next based on task completion status
2. **Researcher Agent**: Gathers comprehensive information about the given topic
3. **Analyst Agent**: Analyzes research data and provides insights, implications, and recommendations
4. **Writer Agent**: Creates professional reports and summaries based on research and analysis

## 📋 Features

- **Intelligent Task Coordination**: Supervisor agent uses LLM to intelligently route tasks
- **Sequential Workflow**: Agents work in sequence (Research → Analysis → Writing)
- **State Management**: Shared state tracks progress and data across agents
- **Tool Integration**: Includes web search capabilities using Tavily
- **Flexible Routing**: Conditional routing based on task completion status
- **Message History**: Maintains conversation history across all agents

## 🚀 Getting Started

### Prerequisites

- Python 3.8+
- OpenAI API key
- Tavily API key (optional, for web search)

### Installation

1. Install required dependencies:
```bash
pip install langchain langchain-openai langgraph langchain-community python-dotenv
```

2. Set up environment variables:
Create a `.env` file in the project root:
```env
OPENAI_API_KEY=your_openai_api_key_here
TAVILY_API_KEY=your_tavily_api_key_here  # Optional
```

### Usage

1. Open the `multiagent.ipynb` notebook
2. Run all cells in order
3. Execute the final cell to test the system:

```python
response = graph.invoke({
    "messages": [HumanMessage(content="What are the benefits and risks of AI in healthcare?")]
})

# Access the final report
if 'final_report' in response:
    print(response['final_report'])
```

## 📖 How It Works

### Workflow

1. **User submits a task** → Supervisor receives it
2. **Supervisor checks state** → Determines what's been completed
3. **Supervisor routes to appropriate agent**:
   - No research → Routes to Researcher
   - Research done, no analysis → Routes to Analyst
   - Analysis done, no report → Routes to Writer
   - All complete → Ends workflow
4. **Agent completes task** → Updates state and returns to Supervisor
5. **Process repeats** until task is complete

### State Management

The system uses `SupervisorState` which includes:
- `messages`: Conversation history
- `next_agent`: Which agent should work next
- `current_task`: The user's task/question
- `research_data`: Output from Researcher
- `analysis`: Output from Analyst
- `final_report`: Output from Writer
- `task_complete`: Completion flag

### Agent Functions

#### Supervisor Agent
- Checks completion status of research, analysis, and report
- Uses LLM to make routing decisions
- Manages overall workflow

<img width="540" height="578" alt="image" src="https://github.com/user-attachments/assets/1e217484-7867-4ab3-aad3-1599ff0df542" />



#### Researcher Agent
- Gathers comprehensive information about the topic
- Includes facts, trends, statistics, and examples
- Saves research data to state

#### Analyst Agent
- Analyzes research data
- Provides insights, implications, risks, and opportunities
- Generates actionable recommendations

#### Writer Agent
- Creates professional reports
- Combines research and analysis
- Formats final output with timestamps

## 🔧 Configuration

### Model Configuration

The system uses OpenAI's GPT models. You can modify the model in Cell 3:

```python
llm = ChatOpenAI(model="gpt-4o", temperature=0)
```

### Tools

The system includes two tools:

1. **search_web**: Web search using Tavily (optional)
2. **write_summary**: Simple summary generation

## 📊 Example Output

When you run a query like "What are the benefits and risks of AI in healthcare?", the system will:

1. **Researcher** gathers information about AI in healthcare
2. **Analyst** analyzes the data and provides insights
3. **Writer** creates a comprehensive report

The final output includes:
- Executive Summary
- Key Findings
- Analysis & Insights
- Recommendations
- Conclusion

## 🛠️ Customization

### Adding New Agents

To add a new agent:

1. Define the agent function:
```python
def new_agent(state: SupervisorState) -> Dict:
    # Agent logic here
    return {
        "messages": [AIMessage(content="Agent message")],
        "next_agent": "supervisor"
    }
```

2. Add to the graph:
```python
workflow.add_node("new_agent", new_agent)
```

3. Update the router to handle the new agent

### Modifying Agent Behavior

Each agent can be customized by modifying:
- System prompts
- LLM parameters
- Output formatting
- State updates

## 🐛 Troubleshooting

### Common Issues

1. **KeyError: 'final_report'**
   - Ensure the workflow completes successfully
   - Check that all agents are properly routing

2. **BadRequestError: Tool calls not responded to**
   - Make sure tool execution node is added to the graph
   - Verify conditional routing handles tool calls correctly

3. **State not updating**
   - Check that agents return proper state dictionaries
   - Verify state keys match the SupervisorState definition

## 📝 Code Structure

```
multiagent.ipynb
├── Cell 0-3: Imports and Setup
├── Cell 4: State Definition
├── Cell 5: Tools Definition
├── Cell 6-7: Basic Agents (Researcher, Writer)
├── Cell 8: Tool Execution Node
├── Cell 9: Basic Graph (without supervisor)
├── Cell 13-14: Supervisor State and Chain
├── Cell 16: Supervisor Agent
├── Cell 17-19: Specialized Agents (Researcher, Analyst, Writer)
├── Cell 20: Router Function
├── Cell 21: Graph Building
└── Cell 23-24: Testing and Output
```

## 🔍 Key Concepts

### Supervisor Pattern
A design pattern where one agent (supervisor) coordinates multiple worker agents, making decisions about task assignment and workflow management.

### State Graph
LangGraph's StateGraph allows building stateful, multi-agent workflows where state is shared across agents.

### Conditional Routing
The router function determines the next agent based on the current state, enabling dynamic workflow control.

## 📚 Dependencies

- `langchain`: Core LangChain functionality
- `langchain-openai`: OpenAI integration
- `langgraph`: Graph-based agent orchestration
- `langchain-community`: Community tools (Tavily)
- `python-dotenv`: Environment variable management

## 🤝 Contributing

Feel free to extend this system by:
- Adding more specialized agents
- Implementing different routing strategies
- Adding new tools and capabilities
- Improving error handling

## 📄 License

This project is part of the Agentic-Rag-with-LangGraph repository.

## 🙏 Acknowledgments

Built using:
- [LangGraph](https://github.com/langchain-ai/langgraph) for agent orchestration
- [LangChain](https://github.com/langchain-ai/langchain) for LLM integration
- [OpenAI](https://openai.com/) for language models
```
