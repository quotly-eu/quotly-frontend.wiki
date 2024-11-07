# i18n

_Eingeführt in 0.3.0_

***

Alle Übersetzungen werden aus der `common.i18n.json` gelesen. Sollte es notwendig sein, es von einer neuen Datei aus zu lesen, kann ein neuer namespace in `ns` hinzugefügt werden.

Um weitere Übersetzungen hinzuzufügen, aktualisiere die Submodule bzw. das Repository [quotly-translations](/quotly-eu/quotly-translations)

Siehe Nutzung: https://react.i18next.com/

## Beispiel
```tsx
import React from 'react';
import { useTranslation } from 'react-i18next';

const CustomComponent = () => {
  const { t } = useTranslation();

  return (
    <div>
      {t('quotly')}
    </div>
  );
};

export default CustomComponent;
```

# useFetch

_Eingeführt in 0.5.0_

***

Um Anfragen bzw. Kommunikation mit den REST-API einfach umzusetzen, wurde das custom Hook `useFetch` eingeführt.

Hierüber wird es ganz einfach möglich sein, Endpunkte zu triggern und ganz einfach die responses zu erhalten.

## Beispiel
```tsx
import React from 'react';
import { useFetch } from 'hooks/useFetch';

import { ApiContext } from 'contexts/ApiContext/ApiContext';

import { User } from 'types/User.type';

const CustomPage = () => {
  const { routes } = useContext(ApiContext);
  const response = useFetch<User[]>(routes.users.path);

  return (
    <div>
      {response.data?.[0].displayName}
    </div>
  );
};

export default CustomPage;
```