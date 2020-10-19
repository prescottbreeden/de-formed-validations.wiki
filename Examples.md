## Basic Examples
* [React Example](https://codesandbox.io/s/wizardly-shadow-yvxeu?file=/src/PersonForm.tsx)
* [Node/Express Example](https://codesandbox.io/s/gallant-tdd-exby7?file=/src/index.js)


## More Examples
* [Codependent Validation Example](#codependent-validation)
* [Nested/Dynamic Validation Example](#nested-forms)

***

## Codependent Validation
There are times when two or more fields on a form are inextricably linked to one another, but generating separate validation messages could lead to confusion. For example, say you have a validation that is dependent on another field that stipulates if Back to the Future is selected from one list, that the only acceptable rating is 10/10. In this situation, a user could select a rating first, then select the movie, and the validation wouldn't trigger until after the form submission.  For a small form this might be an accepted cost, but if it is a long form, it would be nice to let the user know right away that they have entered an invalid state.

Codependent Validation is easily accomplished by creating a function that stipulates which properties of the schema should execute with validateAll. See "validateTogether" below:
```tsx
import React, { useState, FC } from 'react';
import { Dog } from '...';
import { DogValidation } from '...';

export const Example2: FC = () => {

  const [state, setState] = useState<Dog>({
    name: '',
    breed: '',
  });

  const v = DogValidation();

  const validateTogether = (name: string, data: any) => {
    const properties = ['name', 'breed'];
    properties.includes(name) && v.validateAll(data, properties);
  };

  const handleChange = (event: any) => {
    { ... }
    validateTogether(name, updatedState);
  };

  const handleBlur = (event: any) => {
    const { name } = event.target;
    validateTogether(name, state);
  };

  const handleSubmit = (e: any) => { ... };

  return (
    <form onSubmit={handleSubmit}>
      <div>
        <label>Name</label>
        <input
          name="name"
          onBlur={handleBlur}
          onChange={handleChange}
          value={state.name}
        />
        {v.getError('name') && <p>{v.getError('name')}</p>}
      </div>
      <div>
        <label>Breed</label>
        <input
          name="breed"
          onBlur={handleBlur}
          onChange={handleChange}
          value={state.breed}
        />
        {v.getError('breed') && <p>{v.getError('breed')}</p>}
      </div>
      <button>Submit</button>
    </form>
  );
};
```

***

## Nested Forms
Nesting is not uncommon when handling dynamic forms where a user can add as many inputs as they need. Below is an example of a hypothetical form where additional dogs can be added by the user to the form, each requiring editing and submission validations.

### Nested Validation Schema
```tsx
import {useValidation} from 'de-formed-validations';
import {Person, Dog} from '...';

export const DogValidation = () => {
  return useValidation<Person>({
    name: [
      {
        errorMessage: 'Name is required.',
        validation: (val: string) => val.length > 0,
      },
    ],
    breed: [
      {
        errorMessage: 'Must be a breed from valid list.',
        validation: (val: string) => breedList.includes(val),
      },
    ],
  });
};
```
```tsx
import {useValidation} from 'de-formed-validations';
import {Person, Dog} from '...';
import {DogValidation} from '...';

export const PersonValidation = () => {
  const { validateAll: validateDog } = DogValidation();
  return useValidation<Person>({
    name: [
      {
        errorMessage: 'Must be Bob Ross.',
        validation: (val: string) => {
          return val.toLowerCase() === 'bob ross';
        }
      },
    ],
    age: [
      {
        errorMessage: 'Must be at least 18.',
        validation: (val: number) => val >= 18,
      },
    ],
    dog: [
      {
        errorMessage: 'All Dogs must be valid.',
        validation: (dogs: Dog[]) => {
          return dogs.reduce((prev: boolean, dog: Dog) => validateDog(dog), true);
        }
      }
    ]
  });
};
```
### Top Level Form:
```tsx
import React, { useState, FC } from 'react';
import { Dog, Person, emptyPerson } from 'types';
import { PersonValidation } from 'examples/validationSchemas/Person.validation';
import { DogForm } from './DogForm';
import { upsertItem } from 'util/utilities';

export const Example3: FC = () => {

  const [state, setState] = useState<Person>(emptyPerson());
  const [runValidations, setRunValidations] = useState<boolean>(false);

  const {
    validateAll,
    validateOnBlur,
    validateOnChange,
    getError,
  } = PersonValidation();

  const onPersonChange = (event: any) => { ... };
  const handleOnChange = validateOnChange(onPersonChange, state);
  const handleOnBlur = validateOnBlur(state);
  const handleDogChange = (index: number) => (event: any) => { ... };
  const handleSubmit = (e: any) => { ... };

  return (
    <form onSubmit={handleSubmit}>
      <div>
        <label>Name</label>
        <input
          name="name"
          onBlur={handleOnBlur}
          onChange={handleOnChange}
          value={state.name}
        />
        {getError('name') && <p>{getError('name')}</p>}
      </div>
      <div>
        <label>Age</label>
        <input
          name="age"
          onBlur={handleOnBlur}
          onChange={handleOnChange}
          value={state.age}
        />
        {getError('age') && <p>{getError('age')}</p>}
      </div>
      {state.dog.map((dog: Dog, index: number) => (
        <DogForm
          key={index}
          dog={dog}
          onChange={handleDogChange(index)}
          runValidations={runValidations}
        />
      ))}
      <button>Submit</button>
    </form>
  );
};
```
### Nested Form Element:
```tsx
import React, {FC, useEffect} from 'react';
import { Dog } from 'types';
import { DogValidation } from 'examples/validationSchemas/Dog.validation';

type DogFormProps = {
  dog: Dog;
  onChange: (event: any) => any;
  runValidations: boolean;
};

export const DogForm: FC<DogFormProps> = (props) => {

  const { dog, onChange, runValidations } = props;
  const {
    validateOnBlur,
    validateOnChange,
    getError,
    validateAll,
  } = DogValidation();

  const handleDogBlur = validateOnBlur(dog);
  const handleDogChange = validateOnChange(onChange, dog);

  useEffect(() => {
    runValidations && validateAll(dog);
  }, [runValidations]);

  return (
    <>
      <div>
        <label>Dog Name</label>
        <input
          name="name"
          onBlur={handleDogBlur}
          onChange={handleDogChange}
          value={dog.name}
        />
        {getError('name') && <p>{getError('name')}</p>}
      </div>
      <div>
        <label>Breed</label>
        <input
          name="breed"
          onBlur={handleDogBlur}
          onChange={handleDogChange}
          value={dog.breed}
        />
        {getError('breed') && <p>{getError('breed')}</p>}
      </div>
    </>
  );
};
```
