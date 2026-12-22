pipeline {
    agent any

    environment {
        DOCKERHUB_USER = 'elaaazzouz123'
        IMAGE = "${DOCKERHUB_USER}/azzouzela_4fintech3_gestionprojets"
        MAVEN_OPTS = '-Xmx512m'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Maven') {
            steps {
                dir('backend') {
                    sh 'mvn -B clean package -DskipTests'
                }
            }
        }

        stage('Analyse SonarQube') {
            steps {
                withCredentials([string(credentialsId: 'sonar-token', variable: 'SONAR_TOKEN')]) {
                    dir('backend') {
                        sh '''mvn -B org.sonarsource.scanner.maven:sonar-maven-plugin:5.9.0.7382:sonar \
                          -Dsonar.projectKey=gestion-projets \
                          -Dsonar.projectName="Gestion des Projets" \
                          -Dsonar.host.url=http://localhost:9000 \
                          -Dsonar.ws.timeout=300 \
                          -Dsonar.token=$SONAR_TOKEN'''
                    }
                }
            }
        }

        stage('Docker Build') {
            steps {
                dir('backend') {
                    sh "docker build -t ${IMAGE}:${BUILD_NUMBER} -t ${IMAGE}:latest ."
                }
            }
        }

        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds',
                                                  usernameVariable: 'DH_USER',
                                                  passwordVariable: 'DH_PASS')]) {
                    sh 'echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin'
                    sh "docker push ${IMAGE}:${BUILD_NUMBER}"
                    sh "docker push ${IMAGE}:latest"
                }
            }
        }
    }

    post {
        always {
            sh 'docker logout || true'
        }
    }
}
