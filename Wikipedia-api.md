const userData = {
    name: "Moe Lwin Tun",
    nrcNumber: "12/MAGADA(N)150506",
    dateOfBirth: "1997-08-20",
    status: "active"
};

fetch('http://localhost:3000/api/v1/users/register', {
    method: 'POST',
    headers: {
        'Content-Type': 'application/json'
    },
    body: JSON.stringify(userData)
})
.then(response => response.json())
.then(result => console.log('Response:', result))
.catch(error => console.error('Network Error:', error));
