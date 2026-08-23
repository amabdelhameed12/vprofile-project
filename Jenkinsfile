pipeline {
    agent {
        kubernetes {
            yaml """
apiVersion: v1
kind: Pod
metadata:
  labels:
    jenkins-agent: vprofile-ci
spec:
  containers:
  - name: maven
    image: maven:3.9.6-eclipse-temurin-11
    command: ['cat']
    tty: true
    resources:
      requests:
        memory: "256Mi"
        cpu: "100m"
      limits:
        memory: "1536Mi"
        cpu: "1000m"
    volumeMounts:
    - name: m2-cache
      mountPath: /root/.m2
  - name: kaniko
    image: gcr.io/kaniko-project/executor:debug
    command: ['cat']
    tty: true
    resources:
      requests:
        memory: "256Mi"
        cpu: "100m"
      limits:
        memory: "1024Mi"
        cpu: "1000m"
    volumeMounts:
    - name: docker-config
      mountPath: /kaniko/.docker
  volumes:
  - name: m2-cache
    hostPath:
      path: /tmp/m2-cache
      type: DirectoryOrCreate
  - name: docker-config
    secret:
      secretName: dockerhub-secret
      items:
      - key: .dockerconfigjson
        path: config.json
"""
        }
    }
    stages {
        stage('Checkout SCM') {
            steps {
                checkout scm
            }
        }
        stage('Test & Build WAR') {
            steps {
                container('maven') {
                    sh 'mvn clean package -DskipTests --batch-mode'
                }
            }
            post {
                success {
                    archiveArtifacts artifacts: 'target/*.war', allowEmptyArchive: false
                }
            }
        }
        stage('Build & Push Docker Image') {
            steps {
                container('kaniko') {
                    sh """
                    /kaniko/executor \
                      --context=dir://${WORKSPACE} \
                      --dockerfile=Dockerfile \
                      --destination=ahmed17793/vprofileapp:${BUILD_NUMBER} \
                      --destination=ahmed17793/vprofileapp:latest
                    """
                }
            }
        }
    }
    post {
        always {
            cleanWs()
        }
        success {
            // تشغيل وظيفة الـ CD تلقائياً وتمرير رقم البناء لها
            build job: 'vprofile-cd-pipeline', parameters: [
                string(name: 'IMAGE_TAG', value: "${BUILD_NUMBER}")
            ], wait: false
        }
    }
}
