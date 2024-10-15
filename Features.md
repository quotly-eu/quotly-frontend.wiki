# i18n
Alle Übersetzungen werden aus der `common.i18n.json` gelesen. Sollte es notwendig sein, es von einer neuen Datei aus zu lesen, kann ein neuer namespace in `ns` hinzugefügt werden.

Um weitere Übersetzungen hinzuzufügen, aktualisiere die Submodule bzw. das Repository [quotly-translations](/quotly-eu/quotly-translations)

Siehe Nutzung: https://react.i18next.com/

**Beispiel:**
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

***

_Eingeführt in 0.3.0_