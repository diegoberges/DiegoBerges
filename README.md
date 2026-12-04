<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./.github/assets/header-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./.github/assets/header-light.svg" />
  <img alt="diegoberges.ts" src="./.github/assets/header-light.svg" width="100%" />
</picture>

```ts
import { FrontendLead } from "diegoberges";

class Bio extends FrontendLead {
  name = "Diego Berges";
  role = "Frontend Tech Lead";
  company = "Grupo Oesía | Remote";
  location = "Zaragoza, Spain";
  experience = "15+ years";
}

class Focus extends FrontendLead {
  leadership = [
    "Frontend Architecture",
    "Team Coordination",
    "Code Reviews (PRs)",
  ];
  angular = [
    "Angular 20+",
    "Signals",
    "Standalone",
    "Zoneless",
    "Legacy Migrations",
  ];
  frontend = [
    "TypeScript",
    "RxJS",
    "Tailwind CSS",
    "SCSS",
    "Astro",
    "Performance",
  ];
  backend = [".NET Core", "REST APIs", "Oracle", "MySQL", "SQL"];
}
```

<p>
  <a href="https://www.diegoberges.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./.github/assets/btn-portfolio-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./.github/assets/btn-portfolio-light.svg" />
      <img alt="diegoberges.com" src="./.github/assets/btn-portfolio-light.svg" height="32" />
    </picture>
  </a>
  &nbsp;
  <a href="https://www.linkedin.com/in/diegoberges/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./.github/assets/btn-linkedin-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./.github/assets/btn-linkedin-light.svg" />
      <img alt="linkedin/diegoberges" src="./.github/assets/btn-linkedin-light.svg" height="32" />
    </picture>
  </a>
</p>
