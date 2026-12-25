pipeline {
    agent any

    environment {
        DOCKERHUB_USER = 'elaaazzouz123'
        IMAGE_BACK  = "${DOCKERHUB_USER}/azzouzela_4fintech3_gestionprojets"
        IMAGE_FRONT = "${DOCKERHUB_USER}/azzouzela_4fintech3_gestionprojets_front"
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
                sh 'docker start sonarqube'
                sh '''
                    for i in $(seq 1 60); do
                        if curl -s http://localhost:9000/api/system/status | grep -q '"status":"UP"'; then
                            echo "SonarQube est UP"
                            exit 0
                        fi
                        echo "Attente de SonarQube ($i/60)"
                        sleep 10
                    done
                    echo "SonarQube n'a pas demarre"
                    exit 1
                '''
                withCredentials([string(credentialsId: 'sonar-token', variable: 'SONAR_TOKEN')]) {
                    dir('backend') {
                        sh 'mvn -B org.sonarsource.scanner.maven:sonar-maven-plugin:5.9.0.7382:sonar -Dsonar.projectKey=gestion-projets -Dsonar.projectName="Gestion des Projets" -Dsonar.host.url=http://localhost:9000 -Dsonar.ws.timeout=300 -Dsonar.token=$SONAR_TOKEN'
                    }
                }
            }
            post {
                always {
                    sh 'docker stop sonarqube || true'
                }
            }
        }

        stage('Docker Build Back') {
            steps {
                dir('backend') {
                    sh 'docker build -t $IMAGE_BACK:latest -t $IMAGE_BACK:$BUILD_NUMBER .'
                }
            }
        }

        stage('Docker Build Front') {
            steps {
                dir('frontend') {
                    sh 'docker build -t $IMAGE_FRONT:latest -t $IMAGE_FRONT:$BUILD_NUMBER .'
                }
            }
        }

        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'DH_USER', passwordVariable: 'DH_PASS')]) {
                    sh 'echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin'
                    sh 'docker push $IMAGE_BACK:latest'
                    sh 'docker push $IMAGE_BACK:$BUILD_NUMBER'
                    sh 'docker push $IMAGE_FRONT:latest'
                    sh 'docker push $IMAGE_FRONT:$BUILD_NUMBER'
                    sh 'docker logout'
                }
            }
        }
    }
}
