1. Submitted an issue to the Student Wiki repo using my github username. 
2. I was then added to the bcb420-2024 repository and was given my own [repo](https://github.com/bcb420-2024/Hyunwoo_Kwon) where I will be storing my journal entries and assignments.
3. Set up my Student Wiki Page and added my first journal entry.
Added links to my Wiki page and repo to the main Student Wiki [page](https://github.com/bcb420-2024/Student-wiki/wiki/BCB420--2024-Student-Wiki).
4. Downloaded and installed Docker from the docker [website](https://www.docker.com/products/docker-desktop).
5. Created a new Docker image and container: [Pulled](https://hub.docker.com/r/risserlin/bcb420-base-image) Docker image for this course.
- Run docker run -e PASSWORD=changeit -v "$(pwd)":/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2024-arm64
- Checked http://localhost:8787/ to see if I could successfully access RStudio through Docker.