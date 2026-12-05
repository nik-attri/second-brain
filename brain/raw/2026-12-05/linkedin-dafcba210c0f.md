---
author: Rani P.
fetched_at: '2026-12-05T11:19:59.460692Z'
id: dafcba210c0f
lane: lead
published: ''
source: linkedin
title: '🚀 Day 7: Jenkinsfile — Understanding Pipeline Syntax and Structure


  In Day 6, we explored Declarative and Scripted Pipel'
url: https://www.linkedin.com/posts/ranipandu_jenkins-jenkinsfile-devops-activity-7534929301121675264-Mazx
---

🚀 Day 7: Jenkinsfile — Understanding Pipeline Syntax and Structure

In Day 6, we explored Declarative and Scripted Pipelines.

But where do we actually write and maintain these pipelines?

The answer is Jenkinsfile.

What is a Jenkinsfile?

A Jenkinsfile is a text file that defines the steps Jenkins should execute as part of a CI/CD pipeline.

It allows us to manage pipeline code along with our application code in Git.

This approach is called Pipeline as Code.

Basic Jenkinsfile structure

Let's look at a simple Declarative Pipeline:

pipeline {     
       agent any      
        
        stages {        
            stage('Build') {           
                   steps {                
                         echo 'Building application'          
                       }        
                   }          
             stage('Test') {       
                     steps {                
                          echo 'Running tests'           
                       }        
                  }          
            stage('Deploy') {            
                     steps {                
                         echo 'Deploying application'           
                       }        
                   }    
               }      
         post {        
          success {          
               echo 'Pipeline completed!'       
             }        
            failure {        
                 echo 'Pipeline failed!'      
               }   
            } 
         }

Understanding the important sections

1. pipeline
The starting point of a Declarative Pipeline. It contains the complete pipeline definition.

2. agent
Specifies where the pipeline or its stages should execute.
Example: agent any allows Jenkins to use any available agent.

3. stages
Groups the different stages of the pipeline, such as Build, Test and Deploy.

4. stage
Defines an individual stage within the pipeline.

5. steps
Contains the actual commands or actions Jenkins executes.

6. post
Defines actions that run after the pipeline or stage completes, based on its result.

Where do we store a Jenkinsfile?

Usually, we keep it in the root directory of our Git repository.

my-application/ 
 
│ 
├── src/ 
├── Dockerfile 
├── README.md 
└── Jenkinsfile

This makes pipeline changes version-controlled and easier to review.

Why is Jenkinsfile important?

Keeps pipeline logic in Git.
Tracks pipeline changes through version control.
Makes pipelines reusable and easier to maintain.
Helps teams collaborate on CI/CD workflows.

Key takeaway

A Jenkinsfile defines how our CI/CD pipeline runs.

Instead of configuring every step manually in Jenkins, we define the workflow as code and maintain it alongside our application.

Day 8: Jenkins Pipeline — Understanding Stages, Steps and Post Actions.

#Jenkins #Jenkinsfile #DevOps #CICD #PipelineAsCode #Automation #CloudEngineering
