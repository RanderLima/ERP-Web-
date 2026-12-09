from flask import Flask

app = Flask(__name__)

@app.route('/')
def inicio():
    return '<h1>ERP Web</h1><p>Nosso sistema está funcionando!</p>'

if __name__ == '__main__':
    app.run(debug=True)
