### Mijn Omgeving 

`SPRINT 20`

#### SideNav Deploy ERR

##### Issue in slack gedeeld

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

