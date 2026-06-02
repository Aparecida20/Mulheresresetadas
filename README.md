body {
  font-family: 'Poppins', sans-serif;
  background-color: #fff5f7;
  color: #333;
  text-align: center;
  margin: 0;
  padding: 0;
}

header {
  background: linear-gradient(135deg, #e75480, #ff99b3);
  color: white;
  padding: 30px 0;
  box-shadow: 0 4px 10px rgba(0,0,0,0.1);
  animation: fadeIn 1.5s ease-in;
}

form {
  background-color: white;
  display: inline-block;
  padding: 25px;
  margin-top: 40px;
  border-radius: 15px;
  box-shadow: 0 0 15px rgba(231,84,128,0.3);
  animation: fadeIn 2s ease-in;
}

label {
  font-weight: bold;
  color: #e75480;
}

input, select {
  margin: 10px 0;
  padding: 10px;
  width: 80%;
  border: 1px solid #e75480;
  border-radius: 8px;
}

.btn {
  background: linear-gradient(135deg, #e75480, #ff99b3);
  color: white;
  border: none;
  padding: 10px 25px;
  margin: 10px;
  border-radius: 8px;
  cursor: pointer;
  opacity: 1;
  transition: background 0.6s ease, opacity 0.6s ease;
}

/* Fade in/out nos botões */
.btn:hover {
  background: linear-gradient(135deg, #ff99b3, #e75480);
  opacity: 0.8;
}

/* Animação de entrada */
@keyframes fadeIn {
  from { opacity: 0; transform: translateY(-20px); }
  to { opacity: 1; transform: translateY(0); }
}

footer {
  margin-top: 50px;
  padding: 20px;
  background-color: #e75480;
  color: white;
  font-size: 0.9em;
  animation: fadeIn 2.5s ease-in;
}
