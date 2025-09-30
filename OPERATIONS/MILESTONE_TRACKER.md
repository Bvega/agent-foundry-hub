# Milestone Tracker

## M0 – Kickoff
✅ DONE  
- Created Hub repo with roadmap & governance  
- Created 6 sub-repos (orchestrator, adapters, agents, gpt-config, docs, tooling)  
- CI scaffolds added  

## M1 – Repo Bootstrap + Hello World
✅ DONE  
- Orchestrator repo scaffolded and committed  
- CI green in Actions  
- First local run of `/healthz` confirmed  

## M2 – Orchestrator MVP
🎯 NEXT  
- Load `roles.yaml` from agents repo  
- Return dynamic agent roster in `/orchestrate_task`  
- Generate simple deliverables JSON  
- Add Postman test collection  

## M3 – Routing, Auth, Docker & Deploy
⏳ NOT STARTED  
- Secure `/orchestrate_task` with Bearer token  
- Add Dockerfile + CI build step  
- Deploy to staging environment  
