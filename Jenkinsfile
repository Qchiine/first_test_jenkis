pipeline {
    agent any

    tools {
        maven 'maven'
    }

    stages {
        stage('Git Clone') {
            steps {
                checkout scm
                sh 'echo "commit ${env.GIT_COMMIT}"'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn -B clean package'
            }
            post {
                success {
                    archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
                }
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t qchiine/ci-cd-demo:${BUILD_NUMBER} -t qchiine/ci-cd-demo:latest .'
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    docker rm -f ci-cd-demo || true
                    docker run -d --name ci-cd-demo -p 8585:8082 qchiine/ci-cd-demo:latest
                '''
            }
        }

        stage('Smoke Test') {
            steps {
                sh '''
                    for i in $(seq 1 30); do
                        if curl -sf http://localhost:8585/actuator/health > /dev/null; then
                            echo "application UP"
                            curl -s http://localhost:8585/actuator/health
                            exit 0
                        fi
                        sleep 2
                    done
                    echo "application DOWN"
                    docker logs ci-cd-demo
                    exit 1
                '''
            }
        }
    }
}
