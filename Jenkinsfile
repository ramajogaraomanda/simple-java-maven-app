cat << 'EOF' > Jenkinsfile
pipeline {
    agent { label 'slave' }
    stages {
        stage('Build') {
            steps {
                sh 'mvn -B -DskipTests clean package'
            }
        }
    }
}
EOF

