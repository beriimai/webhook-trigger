pipeline {
    agent any

    stages {
        stage('Checkout Source Code') {
            steps {
                echo 'Source code checked out.'
            }
        }

        stage('Build & Execute Script') {
            steps {
                echo 'Running first.py...'
                bat '"C:\\Users\\MAHI\\AppData\\Local\\Python\\bin\\python.exe" first.py'
            }
        }

        stage('Code Stability Check') {
            steps {
                echo 'Checking Python code...'
                bat '"C:\\Users\\MAHI\\AppData\\Local\\Python\\bin\\python.exe" -m py_compile first.py'
            }
        }
    }
}
