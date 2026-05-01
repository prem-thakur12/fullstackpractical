# fullstackpractical
const express = require('express');
const app = express();

app.set('view engine', 'ejs');

app.get('/courses', (req, res) => {
    const courses = [
        "Node.js",
        "MongoDB",
        "React",
        "Express"
    ];

    res.render('courses', { courses }); // pass array
});

app.listen(8000, () => {
    console.log("Server running on port 8000");
});
