Our e-commerce platform is built using Docker and MySQL, is fully containerized (using Docker) and runs on an environment managed by Ansible Playbook. The Pytest-BDD libary enables us to write automatic tests directly from our specifications, which can then be run as part of our Github Actions deploy pipeline.

The majority of our starting requirements have all been met, and use cases and tests were defined for every feature/story.

Furthermore, our documentation and backlog are both living documents that were constantly updated alongside development. 

The final system is fully functional up to the point of payment, and has given us insights about the complex interaction between end-users and database systems and the difficulty of implementing such system in a stable and robust manner.