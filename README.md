# Scale Lab

An interactive system design learning platform. Includes 26 lessons, a 48-question bank and eight mock interview scenarios.

## Run locally

```sh
python3 -m http.server 8000
```
Open http://localhost:8000. No build step or backend required.

## Deploy to Vercel

Push this directory to a GitHub repository, import it into Vercel, select Other as framework, leave build command empty and use the repository root as output directory.

## Structure

- `index.html`: page markup and ordered asset references.
- `assets/css/`: stylesheets in original cascade order.
- `assets/js/`: classic scripts in original execution order; educational content remains embedded in these scripts.

## Educational references

See lesson references in the app. Foundational reading: Martin Kleppmann, Designing Data-Intensive Applications (supplied 2016 early release); IETF RFC 9110/9111, Google SRE, PostgreSQL documentation and AWS Builders Library. Simulations are simplified educational models, not production benchmarks. Scientific review is partial.

## Release status

Release candidate based on 8.6. All extracted scripts pass Node syntax checks. Browser interaction tests remain pending. No license selected; choose one before public reuse. External fonts may require internet access.
