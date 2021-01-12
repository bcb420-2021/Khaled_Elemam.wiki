
Welcome to the Khaled_Elemam wiki!
I will have my journal entries here.

## Entry 1: Account set up

- I set up by course github account and joined the course organization.
- I installed Docker on my desktop.
- I created a new image and container from the BCB420 Dockerfile using the command 
```
docker run -e PASSWORD=changeit --rm \
  -v "$(pwd)":/home/rstudio/projects -p 8787:8787 \
  risserlin/bcb420-base-image:winter2021
```

