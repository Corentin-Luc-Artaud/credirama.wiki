# Roadmap
 
## Project key dates
*   Tuesday, Oct 1st at midnight. Scope definition, main scenarios
*   Wednesday, Oct 10th at midnight. Component diagram, roadmap
*   Nov 9th: POC ready, oral defense
*   February 28th, 2020: final demo, oral defense
*   March 6th, 2020: delivery of video
:
See [Project-key-dates](https://github.com/gmolines/AL5A#project-key-dates)

## Very urgent  
:+1: See again how to can we apply our architecture skills on "piloting Kibana", rewriting scenarios  
- Define the datatypes and detailed interfaces between components
- Choose 2 transversal scenarios 

## Prioritized roadmap (on a short-term)
### Getting the requirement and designing the system
:+1: Define the scope of our system   [Features and scope of our system](https://github.com/Corentin-Luc-Artaud/credirama/blob/master/deliverables/architecture.pdf)  
:+1: Define userstories (and sizing them) for the first delivery [First delivery user stories](https://github.com/Corentin-Luc-Artaud/credirama/wiki/MVP)  
:+1: Define the component diagram   [Component diagram](https://github.com/Corentin-Luc-Artaud/credirama/wiki/Component-diagram)  
:+1: Defining the plan/milestones [Plan](https://github.com/Corentin-Luc-Artaud/credirama/wiki/Plan)   
- Define the sequence diagram  


### Setup the work environment
- Choose the technologies that we will use and justify
- Setup the Kanban, define workflows, setting up the labels, issues, 
- Define the working conventions (naming convention, working with git, code guidelines ..)
- Setup the software factory: Build orchestrator, Binary repository, Static code analyser

### Implementation
- Coding a walking skeleton (from the first interface until Data visualizer)  
- Implementing the components gradually in parallel to the data visualization part.  
- Creating a generator module to inject data and test our visualization engine.  
  
## Future enhancements (long-term development)
After the MVP delivery, we plan to expand the data available for the analyst (transactions documents). We plan also to give the analyste the possibility to pilot the visualizer in order to create dashboards and saving their configurations for reuse purpose. For the bank, we will add saving account features and more control for the banker.

