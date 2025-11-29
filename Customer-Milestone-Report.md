## 1. What is Accomplished  
### Requirements  
The demo MVP shows the platform’s main ideas utilizing several technologies. Its strengths are the embedded map, easy-to-use interface for posting services or needs, and a real-time chat system. The deployment and technology choices worked well. Pre-generated demo data helped showcase the platform, but not rehearsing enough made it harder to present interesting ideas from different user perspectives.

The demo MVP meets most requirements but relies heavily on direct messaging. For the final project, adding a public chat feature for user posts is important while maintaining the current setup. Improving profile views to build user trust is also needed. Other current limitations should also be addressed.
### Configuration Management
The project utilizes Docker Compose to manage containers (backend-1, frontend-1, db, and redis) for both development and production environments. It utilizes a .env file for settings and a Makefile to run scripts that generate mockup data, making deployment easy across different platforms. Only the NGINX server in production is not containerized.

To set up the development environment, clone the GitHub repository and run 'make build' to or use Docker Compose commands. Keeping migration scripts separate made it easier to identify and resolve issues. The “make build” and “make demo” commands do the following:

`docker compose build`
 ###`#Start all services`
`docker compose up -d`
 ###`#Run migrations`
`docker compose exec backend python manage.py migrate`
 ###`#Create demo data`
`docker compose exec backend bash -c "cd /code && DJANGO_SETTINGS_MODULE=hive_project.settings python setup_demo.py"`
## 2. Use of AI  
I utilized AI tools extensively in this project, both to save time and to learn faster. I created mockups with Figma Make, then used those files with my backend and API. I initially built the backend and API manually, but as deadlines tightened, I reviewed the codebase with the help of multiple AI tools to ensure that the frontend, backend, and API worked together seamlessly. I learned to use AI tools like Cursor and checked the code they made. I utilized various separate tools to review AI-written code, created documentation, and tracked AI-generated code to maintain high quality with Playwright MCP, E2E, and unit tests. Using AI tools while learning about them helped me understand both the code and the tools; however, it required careful review and testing to maintain quality.  
## 3. Demo Presentation  
The MVP effectively showcased critical main features. Pre-generated demo data made it easier to showcase what the platform can do, but not practicing enough meant I couldn’t demonstrate as many interesting ideas from different user perspectives. Audience generally liked the UI/UX, indicating that the design effectively met the primary needs. The presentation would have been better with more time to rehearse and plan.
## 4. What Went Well  
The UI/UX elements of the project were generally well-received by the audience, indicating that the design effectively reflected the key requirements of such a platform. The embedded map layout, clear service posting interface, and fully-fledged real-time chat system were successfully implemented and demonstrated. Deployment practices and technology choices were appropriate and correctly applied. The pre-generated demo data effectively showcased platform capabilities, and the overall technical implementation was solid.
## 5. What Went Wrong  
Key difficulties included the absence of public chat functionality for posts of wants and needs. Trust elements, such as not displaying full profiles and the inability to upload media for service verification, are missing. The current implementation relies heavily on direct messaging, which limits community engagement and participation. Requirements and design took too long, causing implementation to start late and increasing reliance on AI coding tools. While AI tools boost productivity, tracking and reviewing generated code is cumbersome and decreases overall knowledge of the codebase. During the demo, the MVP was a good product, but the presentation could have been improved with more time to rehearse and refine it.  
## 6. What Would I Do Differently  
If I were to do this again, I would write down the requirements in the first week, create mockups and select the tech stack in the second week, and start building immediately. This would mean a reduced need for AI coding tools and a better understanding of the codebase. AI tools help with speed, but checking their code can be challenging and may make you less familiar with the project. The MVP was strong, but the presentation would have been better with more practice. Next time, I would focus on adding public chat for posts and events, making profiles more visible to build trust, and letting users upload media to verify services. I would also update the karma and reputation system so users can see negative experiences and trust the platform more.