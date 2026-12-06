pipeline {
    agent { label 'Jenkins-Agent' }

    tools {
        jdk 'Java21'
        maven 'Maven3'
    }
	    environment {
	    APP_NAME = "register-app-pipeline"
            RELEASE = "1.0.0"
            DOCKER_USER = "varmaprabhakar18"
            DOCKER_PASS = 'dockerhub'
            IMAGE_NAME = "${DOCKER_USER}" + "/" + "${APP_NAME}"
            IMAGE_TAG = "${RELEASE}-${BUILD_NUMBER}"
    }

    stages {
        stage('Cleanup Workspace') {
            steps {
                cleanWs()
            }
        }

        stage('Checkout from SCM') {
            steps {
                git branch: 'main',
                    credentialsId: 'github',
                    url: 'https://github.com/varmaprabhakar18/register-app.git'
            }
        }

        stage('Verify Environment') {
            steps {
                sh 'java -version'
                sh 'mvn -version'
            }
        }

        stage('Build Application') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Test Application') {
            steps {
                sh 'mvn test'
            }
        }

        stage('SonarQube Analysis') {
            steps {
						withSonarQubeEnv('jenkins-sonarqube') {
							sh 'mvn sonar:sonar'
					}
            }
        }
	    stage("Quality Gate"){
           steps {
               script {
                    waitForQualityGate abortPipeline: false, credentialsId: 'jenkins-sonarqube-token'
                }	
            }
}
        stage("Build & Push Docker Image") {
            steps {
                script {
                    docker.withRegistry('',DOCKER_PASS) {
                        docker_image = docker.build "${IMAGE_NAME}"
                    }

                    docker.withRegistry('',DOCKER_PASS) {
                        docker_image.push("${IMAGE_TAG}")
                        docker_image.push('latest')
                    }
                }
            }

       }
	   
//	stage('Trivy Scan') {
//	steps {
//		sh '''
//		sudo docker container prune -f || true
//		sudo docker image prune -f || true
//		
//		sudo mkdir -p /home/ubuntu/trivy-cache
//		
//		sudo docker run --rm \
//		-v /var/run/docker.sock:/var/run/docker.sock \
//		-v /home/ubuntu/trivy-cache:/trivy-cache \
//		-e TMPDIR=/trivy-cache \
//		aquasec/trivy:latest image \
//		--cache-dir /trivy-cache \
//		varmaprabhakar18/register-app-pipeline:latest \
//		--no-progress \
//		--scanners vuln \
//		--severity HIGH,CRITICAL \
//		--format table \
//		--exit-code 0
//		'''
//		}
//	}
	    
		stage ('Cleanup Artifacts') {
           steps {
               script {
                    sh "docker rmi ${IMAGE_NAME}:${IMAGE_TAG}"
                    sh "docker rmi ${IMAGE_NAME}:latest"
               }
          }
       }

    }
}
