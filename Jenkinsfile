@Library("Shared") _
pipeline {
    agent {label "vinod"}

    stages {
        
        stage("hello"){
            steps{
                script{
                    hello()
                }
            }
        }
        stage('Clone') {
            steps {
                script{
                clone("https://github.com/jatinsolanki9811/django-notes-app","main")
                }
            }
        }
        stage('Build'){
            steps{
                script{
                docker_build("notes-app","latest","jackman20")
                }
            }
        }
        stage('Push to docker hub'){
            steps {
                script{
                    docker_push("notes-app","latest","jackman20")
                }
            }
        }
        stage('Deploy') {
            steps {
                echo "This is deploying the file"
                sh "sed -i 's|image: django_app|image: jackman20/notes-app:latest|' docker-compose.yml"
                sh "sed -i 's|image: nginx|image: jackman20/notes-nginx:latest|' docker-compose.yml"
                sh "docker compose down || true"
                sh "docker compose up -d --build"
            }
        }
    }
}
