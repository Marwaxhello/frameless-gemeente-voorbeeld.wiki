### Mijn Omgeving 

`SPRINT 20`

#### SideNav Deploy ERR

Bij mijn omgeving bleef de deployment falen, en dit gebeurde net nadat ik de sidenav had gepusht, realiseerde ik me later. Eerst kreeg ik een pnpm-versie-error die ik dacht op te lossen door het te installeren, maar het probleem bleef hetzelfde. Daarna kreeg ik een foutmelding over een ongedefinieerd document, maar ik kon nergens een dergelijk document vinden. Mijn collega's konden het ook niet vinden en vermoedden dat het waarschijnlijk verband hield met de sidenav die ik had geïmporteerd uit de Den Haag-repo. Toen ging Robbert de sidenav in de Den Haag-repo controleren.

<img width="500" alt="Screenshot 2024-06-10 at 11 14 22" src="https://github.com/Marwaxhello/frameless-gemeente-voorbeeld/assets/112861555/ef71c0e5-b94f-4ea7-808b-2065f754efc9">

Hier heb ik wijzigingen aangebracht en een [pullrequest](https://github.com/nl-design-system/denhaag/pull/1525/files) ingediend bij Den Haag. Deze wijzigingen werden goedgekeurd en mijn foutmelding was opgelost.

##### Issue in slack gedeeld

<img width="500" alt="Screenshot 2024-06-10 at 11 08 33" src="https://github.com/Marwaxhello/frameless-gemeente-voorbeeld/assets/112861555/4480caab-83e1-4aaa-bc68-9a6e1f1c263a">


```js
import {
  Article,
  BreadcrumbNavLink,
  BreadcrumbNav,
  BreadcrumbNavSeparator,
  Document,
  Heading1,
  Heading2,
  Link,
  Paragraph,
  Page,
  PageContent,
} from '@utrecht/component-library-react';
import { Sidenav, SidenavItem, SidenavLink, SidenavList } from '@gemeente-denhaag/sidenav';

import { HeaderIngelogd } from '@/components/ExampleHeader/HeaderIngelogd/HeaderIngelogd';
import { ExampleFooter } from '@/components/ExampleFooter/ExampleFooter';
import { Card } from '@/components/Card/Card';
```

```js
import {
  IconCurrencyEuro,
  IconLayoutGrid,
  IconInbox,
  IconArchive,
  IconHome,
  IconParking,
  IconBuildingCommunity,
  IconUser,
} from '@tabler/icons-react';
```

```js
import { useForm } from 'react-hook-form';
import { useRouter } from 'next/navigation';
```

```js
import '@/app/styling/css/detail-page.css';
import '@utrecht/design-tokens/dist/index.css';
import '@/app/styling/css/mijn-omgeving.css';
```

```js
export default function Home() {
  const router = useRouter();
  const {
    register,
    handleSubmit,
    watch,
    formState: { errors },
  } = useForm<{ [key: string]: string }>();
```

```js
 <Article id="main" className="voorbeeld-main-layout voorbeeld-toptask-layout">
            <div className="voorbeeld-sidenav-layout">
              <Sidenav>
                <SidenavList>
                  <SidenavItem className="voorbeeld-sidenav-spacing">
                    <SidenavLink current href="#">
                      <IconLayoutGrid />
                      Overzicht
                    </SidenavLink>
                  </SidenavItem>

                  <SidenavItem>
                    <SidenavLink href="#">
                      <IconInbox />
                      Berichten
                    </SidenavLink>
                  </SidenavItem>
                  <SidenavItem className="voorbeeld-sidenav-spacing">
                    <SidenavLink href="#">
                      <IconArchive />
                      Mijn zaken
                    </SidenavLink>
                  </SidenavItem>
                </SidenavList>
              </Sidenav>
```

```css
  margin-inline: auto;
  padding-inline: var(--voorbeeld-space-block-cat);
  max-inline-size: calc(var(--utrecht-article-max-inline-size) * 1.2);
  inline-size: 100%;
}
```

