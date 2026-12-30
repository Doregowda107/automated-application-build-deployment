
pipeline {
    agent any

    environment {
        JAVA_HOME = 'C:\\Program Files\\Eclipse Adoptium\\jdk-21.0.12.101-hotspot'
        PATH = "${JAVA_HOME}\\bin;${env.PATH}"
        TZ = 'Asia/Kolkata'
        JAVA_TOOL_OPTIONS = '-Duser.timezone=Asia/Kolkata'
        IMAGE_NAME = 'automated-petclinic'
        DB_CONTAINER = 'petclinic-db'
        APP_CONTAINER = 'petclinic-app'
        DOCKER_NETWORK = 'petclinic-network'
        POSTGRES_PASS = credentials('petclinic-db-password')
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
                echo 'GitHub source code checked out successfully'
            }
        }

        stage('Verify Java and Docker') {
            steps {
                bat 'java -version'
                bat 'mvnw.cmd -version'
                bat 'docker version'
            }
        }

        stage('Build') {
            steps {
                bat 'mvnw.cmd clean package -DskipTests'
            }
        }

        stage('Test') {
            steps {
                bat 'mvnw.cmd test'
            }
        }

        stage('Docker Image Build') {
            steps {
                bat 'docker build -t %IMAGE_NAME%:%BUILD_NUMBER% .'
            }
        }

        stage('Validate Database') {
            steps {
                bat 'docker exec %DB_CONTAINER% pg_isready -U petclinic -d petclinic'
                bat 'docker network inspect %DOCKER_NETWORK%'
            }
        }

        stage('Deploy Application') {
            steps {
                bat 'docker rm -f %APP_CONTAINER%'

                bat '''
                docker run -d ^
                --name %APP_CONTAINER% ^
                --network %DOCKER_NETWORK% ^
                -p 8082:8080 ^
                -e SPRING_PROFILES_ACTIVE=postgres ^
                -e POSTGRES_URL=jdbc:postgresql://petclinic-db:5432/petclinic ^
                -e POSTGRES_USER=petclinic ^
                -e POSTGRES_PASS=%POSTGRES_PASS% ^
                --restart unless-stopped ^
                %IMAGE_NAME%:%BUILD_NUMBER%
                '''
            }
        }

        stage('Health Check') {
            steps {
                bat 'docker ps'
                bat 'docker logs --tail 50 %APP_CONTAINER%'
                bat '''
                powershell -NoProfile -Command "$ok=$false; for($i=0; $i -lt 30; $i++){try{$r=Invoke-WebRequest -UseBasicParsing http://localhost:8082/; if($r.StatusCode -eq 200){$ok=$true; break}}catch{}; Start-Sleep -Seconds 5}; if(-not $ok){exit 1}"
                '''
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: PetClinic deployed with PostgreSQL!'
        }
        failure {
            echo 'FAILED: Check Jenkins Console Output.'
        }
    }
}
