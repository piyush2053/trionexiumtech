# React + Vite

## Quote form email delivery

The quote form posts to FormSubmit's free AJAX endpoint and forwards enquiries to
`info@trionexiumtechnologies.com`. No application backend, database, API key, or
additional dependency is required. FormSubmit processes the submitted data.

After deploying, submit a test enquiry from the website. Check the recipient's
inbox (including spam) for FormSubmit's activation email and click its activation
link. Then submit another enquiry and verify all six fields arrive and replying
addresses the visitor. Delivery is not verified until this mailbox check is done.
The first submission should not be relied on as a delivered enquiry.

The UI shows success only after an accepted API response. Failures retain the
entered details and offer retry or direct email. Visitor confirmation emails are
not sent because FormSubmit does not support autoresponses for AJAX submissions.

Provider documentation: https://formsubmit.co/documentation

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Oxc](https://oxc.rs)
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/)

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the ESLint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io) in your project.
