# Import

`Import` statements should be categorized and then alphabetized by import location (filename or module name).

The major categories with line breaks between should be:

  1. Standard Library Modules
  1. Third Party Modules
  1. Riipen External Modules
  1. Internal Modules
  1. Relative Imports

Multiple named imports should be alphabetized. Relative imports should be "alphabetized" which includes parent imports being grouped together and sibling imports being grouped together.

An example from our React web project:

```javascript
import utils from 'utils';

import get from 'lodash/get';
import PropTypes from 'prop-types';
import queryString from 'query-string';
import React from 'react';
import FaPencil from 'react-icons/lib/fa/pencil';
import { connect } from 'react-redux';

import {
  Button,
  ContentBox,
  Headline,
  Pill,
  Text,
} from '@riipen/components-simple';

import Location from 'src/components/Data/Location';
import { ProfileItemEmpty } from 'src/components/ProfileMeta';
import visit from 'src/helpers/visit';
import currentUserSelector from 'src/selectors/currentUser';

import css from '../index.css';
import BiographyForm from './form';
```

Notice parent imports precede sibling imports in the relative section.
