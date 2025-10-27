<form id="contactForm"<form id="contactForm">

10

11

12

13

14

<button>Send</button>

</form>

<pre id="result"></pre>

<script>

const form document.getElementById('contactForm');

15

16

form.addEventListener('submit', async (e) => {

e.preventDefault();

17

18

const data{

name: form.name.value,

19

email: form.email.value,

20

21

;

message: form.message.value

22

const res await fetch('/api/contact', {

23

24

method: 'POST',

headers: ['Content-Type': 'application/json'},

25

body: JSON.stringify(data)

26

});

27

const json await res.json();

28

document.getElementById('result').textContent = JSON.stringify(json, null, 2);

29

});

30

</script>

31 </body>

32 </html>form.message.value2app.post('/api/contact', async (req, res) => {

37 try {

38

const { error, value} = contactSchema.validate(req.body);

39

40

if (error) return res.status(400).json({ success: false, error: error.details[0].message });

41 const contacts = await readContacts();

42

const newContact = { id: contacts.length + 1, ...value, createdAt: new Date().toISOString() };

43

contacts.push(newContact);

44 await writeContacts (contacts);

45

46

// optionally: enqueue email send here

res.status(201).json({ success: true, data: newContact });

47 } catch (err) {

48

49

console.error(err);

res.status (500).json({ success: false, error: 'Server error' });

58 }

51 });

52

53 // List contacts

54 app.get('/api/contact', async (req, res) => {

55 const contacts = await readContacts();

56 res.json(contacts);

57 });

58

59 const PORT = process.env.PORT || 5000;

60 app.listen(PORT, ()=> console.log('ContactFormX demo running on $(PORT}`));

61

PROBLEMS 5

OUTPUT

DEBUG CONSOLE

TERMINAL

PORTSapp.postcontacts.length>PORT-5000

MONGO_URI-mongodb+srv://<user>: <pass>@clustero.mongodb.net/contactformx?retryWrites=true&w=majority

ADMIN_EMAIL-admin@example.com

SMTP_HOST=smtp.example.com

1

2

3

4

5 SMTP PORT-587

6

SMTP USER-username

7

SMTP_PASS-passwordsmtp.example.com// models/contact.js

2

const mongoose = require('mongoose');

3

4 const ContactSchema new mongoose.Schema ([

5

6

7

8

name: type: String, required: true, trim: true },

email: { type: String, required: true, trim: true ),

message: { type: String, required: true },

), { timestamps: true });

9

10

module.exports = mongoose.model('Contact', ContactSchema);
