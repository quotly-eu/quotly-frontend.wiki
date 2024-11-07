# useFetch
Um Anfragen bzw. Kommunikation mit den REST-API einfach umzusetzen, wurde das custom Hook `useFetch` eingeführt.

Hierüber wird es ganz einfach möglich sein, Endpunkte zu triggern und ganz einfach die responses zu erhalten.

## Beispiel
```tsx
import React from 'react';
import { useFetch } from 'hooks/useFetch';
import { ApiContext } from 'contexts/ApiContext';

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

***

_Eingeführt in 0.5.0_