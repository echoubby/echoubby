```console
$ whoami
echoubby, 1337 (42 network) student in Morocco
$ cat focus
full stack and DevOps
```

## MAR Leaderboard

A website for 1337 students: levels and ranks, live validations, who sits where in the clusters, deadlines, and the fastest route to a level or an RNCP title. In English and French, at [marleaderboard.me](https://marleaderboard.me).

<a href="https://marleaderboard.me">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/leaderboard-dark.png">
    <img src="images/leaderboard-light.png" alt="The Leaderboard page of MAR Leaderboard, with demo data">
  </picture>
</a>

<sub>Screenshot with demo data. The site needs a 42 login, and its code is private.</sub>

- **No runtime dependencies:** one Node.js process, and plain JavaScript in the browser with no build step.
- **One shared API limit:** everything runs on 1,200 requests an hour to the 42 API, so heavy jobs run at night and visitors go first.
- **Deploys itself:** once the tests pass on GitHub Actions, the Azure server updates itself.

## Other projects

- [WebServ](https://github.com/ErabaReta/WebServ): an HTTP server written from scratch in C++, made in a team of three
- [inception](https://github.com/echoubby/inception): several services, each in its own Docker container
- [minishell](https://github.com/echoubby/minishell): a small Unix shell in C
- [philo](https://github.com/echoubby/philo): the dining philosophers problem in C
- [fractol](https://github.com/echoubby/fractol): Mandelbrot and Julia fractals in C

## Tools

JavaScript, Node.js, C, C++, Docker, Linux, GitHub Actions, Azure
