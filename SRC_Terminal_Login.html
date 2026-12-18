<?php
// Page the user is sent to after a successful login.
$redirectTarget = 'SRC report center.html';
$loginSucceeded = false;
$user = '';

// Validate the submitted credentials before rendering the page.
if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $user = $_POST['User'] ?? '';
    $password = $_POST['Pass'] ?? '';
    $loginSucceeded = ($user === 'Henry' && $password === 'PcObIg==');
}
?>
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <link rel="shortcut icon" href="SRC LOG0.png" type="image/x-icon" />
    <title>SRC Terminal Login</title>
    <link rel="stylesheet" href="Style.css">
</head>
<body>
    <h1>Welcome, Admin</h1>

    <form action="<?= htmlspecialchars($_SERVER['PHP_SELF'], ENT_QUOTES, 'UTF-8') ?>" method="post">
        <input type="text" name="User" size="30" placeholder="Username">
        <input type="password" name="Pass" size="30" placeholder="Password">
        <input type="submit" value="Submit">
    </form>

    <?php if ($_SERVER['REQUEST_METHOD'] === 'POST'): ?>
        <?php if ($loginSucceeded): ?>
            <p>Welcome, <?= htmlspecialchars($user, ENT_QUOTES, 'UTF-8') ?>! Redirecting in 3 seconds...</p>
        <?php else: ?>
            <p>Wrong username or password</p>
        <?php endif; ?>
    <?php endif; ?>

    <script>
    // Characters used to randomly corrupt the text.
    const G="█▓▒░▌▐╪╫¤¿§Ø∆µ£%ù$*#@!?<>/\\|~^";

    // Return a random integer between 0 and n - 1.
    const rnd=n=>Math.floor(Math.random()*n);

    // Replace part of the text with random glitch characters.
    const corrupt=(t,p=.2)=>[...t].map(c=>c=== " "||Math.random()>p?c:G[rnd(G.length)]).join("");

    // Save original text so each heading and paragraph can be restored.
    const textElements=[...document.querySelectorAll("h1, p")];
    textElements.forEach(e=>e.dataset.original=e.textContent);

    // Configure the glitch interval and the time before text is restored.
    const GLITCH_SPEED=900;
    const CHARACTER_SWITCH_DURATION=250;

    // Briefly glitch each heading and paragraph at the configured interval.
    setInterval(()=>{
        textElements.forEach(e=>{
            e.textContent=Math.random()<.3?e.dataset.original:corrupt(e.dataset.original,.2);
            setTimeout(()=>e.textContent=e.dataset.original,CHARACTER_SWITCH_DURATION);
        });
    },GLITCH_SPEED);

    // Redirect successful logins to the SRC report center after three seconds.
    <?php if ($loginSucceeded): ?>
    setTimeout(() => {
        window.location.href = <?= json_encode(rawurlencode($redirectTarget)) ?>;
    }, 3000);
    <?php endif; ?>
    </script>
</body>

































































































    
<!--Were you looking for something ?-->
