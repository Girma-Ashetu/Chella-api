# Chella API

A TypeScript backend built with NestJS and MongoDB/Mongoose. The application contains modules for user accounts, tasks, referrals, exchange rates, and transactions.

## Project structure

- `src/users` — user controllers, services, DTOs, and schemas.
- `src/tasks` — task endpoints and persistence.
- `src/referrals` — referral endpoints and persistence.
- `src/exchange-rate` — exchange-rate endpoints and services.
- `src/transactions` — transaction endpoints and persistence.
- `src/commons/guards` — JWT authentication guard and strategy.
- `src/app.module.ts` — application module and configuration wiring.

## Local development

Install dependencies with a Node.js version supported by the NestJS dependencies:

```bash
npm install
```

Review the database configuration in `src/app.module.ts` and authentication configuration in `src/commons/guards/jwt.strategy.ts` before starting. Use your own local development configuration.

```bash
npm run start:dev
```

## Available commands

```bash
npm run build        # compile the application
npm run start:prod   # run the compiled application
npm test             # run configured unit tests
npm run test:e2e     # run configured end-to-end tests
npm run test:cov     # collect test coverage
npm run lint         # run ESLint with automatic fixes
```

## Stack

NestJS · TypeScript · MongoDB · Mongoose · Passport JWT · bcrypt · class-validator

## License

`package.json` currently declares this project `UNLICENSED`. The previous framework starter README did not define a project-specific license.
