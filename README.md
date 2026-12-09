# EngineeringTeam Crew

This is EngineeringTeam Crew project, using [crewAI](https://crewai.com). This project mainly uses multi-agent AI system leveraging the powerful and flexible framework provided by crewAI. The goal is to enable the agents to collaborate effectively on complex tasks, maximizing their collective intelligence and capabilities.

## Installation

The project needs Python >=3.10 <3.14 installed on the system. This project uses [UV](https://docs.astral.sh/uv/) for dependency management and package handling, offering a seamless setup and execution experience.

First, if you haven't already, install uv:

```bash
pip install uv
```

Install the dependencies:

(Optional) Lock the dependencies and install them by using the CLI command:
```bash
crewai install
```
### Customizing

**Add your `GOOGLE_API_KEY` into the `.env` file**

- Modify `src/engineering_team/config/agents.yaml` to define the agents
- Modify `src/engineering_team/config/tasks.yaml` to define the tasks
- Modify `src/engineering_team/crew.py` to add logic, tools and specific args
- Modify `src/engineering_team/main.py` to add custom inputs for agents and tasks

## Running the Project

Run this from the root folder of project:

```bash
$ crewai run
```

This command initializes the engineering_team Crew, assembling the agents and assigning them tasks as defined in configuration.

## Understanding Your Crew

The engineering_team Crew is composed of multiple AI agents, each with unique roles, goals, and tools. These agents collaborate on a series of tasks, defined in `config/tasks.yaml`, leveraging their collective skills to achieve complex objectives. The `config/agents.yaml` file outlines the capabilities and configurations of each agent in your crew.
