# JavaScript
* avoid ternary operator (`condition?expression1:expression2`)
* do not use `../` in imports (always go down)
* avoid `ref`
* use [template literals](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Template_literals)
* prefer typescript (.tsx)
* use CamelCase

## React
* avoid class components
* prefer arrow function components
* define `propTypes`, possible types are `bool`, `string`, `func`, `array`, `object`, `number` (see https://www.npmjs.com/package/prop-types)
* `useState`
* [`useEffect`](https://react.dev/reference/react/useEffect). In particular for asynchronous calls to the server that updates the state. See also the impact of its second parameter [here](https://react.dev/reference/react/useEffect#examples-dependencies)
* `useHistory`

Full component syntax example:
```
import { useState, useEffect } from 'react';
...
const Component = ({target, disabled}) => {
    const [configuration, setConfiguration] = useState({ color: 'blue', length: 10, length: 0 });

    useEffect(() => {
        asynchronousCallToRetrieveConfiguration().then((configuration) => {
             setConfiguration(configuration);
        });
    }, []);

    const _incrementLength = () => {
        setConfiguration({
            ...configuration,
            length: configuration.length +1
        });
    };

    return ...;
}

Component.propTypes = {
    target: PropTypes.string.isRequired,
    disabled: PropTypes.bool,
}
```

## Internationalization (react-intl)
* `useIntl`
```
import { useIntl } from 'react-intl';
...
const intl = useIntl();
```
* `FormattedMessage`

## Graylog components
* `components/common/Select`: use `clearable={false}` to ensure there is always a value
* `useStore`

## Jest
* `jest.mock(module_name)` to [mock a module](https://jestjs.io/docs/mock-functions#mocking-modules)
* `jest.fn()` to [mock a function](https://jestjs.io/docs/mock-functions#using-a-mock-function)

# Java

* use CamelCase
* do not omit brackets around if with one statements
  
  incorrect
  ```java
            if (messageSummary.getTimestamp().isBefore(date))
                date = messageSummary.getTimestamp();
  ```
  correct
  ```java
            if (messageSummary.getTimestamp().isBefore(date)) {
                date = messageSummary.getTimestamp();
            }
  ```
* Avoid abbreviations

  incorrect
  ```java
    EventNotificationContext ctx;
  ```
  correct
  ```java
    EventNotificationContext context;
  ```
* Avoid dead code, such as dead imports