# React + Redux Form Builder

A dynamic form builder application built with React, TypeScript, Material-UI, Redux, and Zod validation. Users can create, configure, preview, and manage dynamic forms with various field types and validation rules.

## Features

### 🏗️ Form Building
- **7 Field Types**: Text, Number, Textarea, Select, Radio, Checkbox, and Date
- **Validation Rules**: Required, min/max length, email format, password rules, and custom validation
- **Derived Fields**: Auto-computed fields based on parent field values
- **Field Management**: Add, edit, delete, and reorder fields
- **Real-time Configuration**: Configure field properties with immediate feedback

### 👀 Form Preview
- **Live Preview**: See forms exactly as end users will experience them
- **Real-time Validation**: Instant validation feedback with error messages
- **Derived Field Computation**: Automatic calculation of derived field values
- **Form Submission**: Test form submission with validation

### 💾 Form Management
- **Persistent Storage**: All forms saved in localStorage
- **Form Library**: View, edit, and delete saved forms
- **Form Metadata**: Creation and update timestamps
- **Form Statistics**: Field count and derived field indicators

### 🛠️ Technical Features
- **TypeScript**: Full type safety throughout the application
- **Redux Toolkit**: Predictable state management
- **Material-UI**: Modern, responsive design
- **Zod Validation**: Schema-based validation with custom rules
- **React Router**: Client-side routing
- **Responsive Design**: Works on desktop and mobile devices

## Getting Started

### Prerequisites
- Node.js (version 14 or higher)
- npm or yarn

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd react-redux-form-builder
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm start
```

4. Open [http://localhost:3000](http://localhost:3000) to view it in the browser.

### Available Scripts

- `npm start` - Runs the app in development mode
- `npm build` - Builds the app for production
- `npm test` - Launches the test runner
- `npm eject` - Ejects from Create React App (one-way operation)

## Usage

### Creating a Form

1. Navigate to **Create Form** page
2. Enter a form name
3. Select a field type from the dropdown
4. Click "Add Field" to add it to your form
5. Configure each field:
   - Set label and default value
   - Toggle required status
   - Add validation rules
   - Configure options for select/radio fields
   - Set up derived field logic if needed
6. Click "Save Form" when finished

### Field Types and Configuration

#### Text Input
- Basic text input with validation
- Supports email and password validation rules

#### Number Input
- Numeric input with validation
- Automatic type conversion

#### Textarea
- Multi-line text input
- Configurable rows

#### Select Dropdown
- Dropdown with custom options
- Each option has label and value

#### Radio Buttons
- Radio button group
- Custom options with labels

#### Checkbox
- Boolean input
- True/false values

#### Date Picker
- Date input with validation
- ISO date format

### Validation Rules

- **Required**: Field must have a value
- **Min Length**: Minimum character count
- **Max Length**: Maximum character count
- **Email**: Valid email format
- **Password**: Minimum 8 characters with at least one number
- **Custom**: User-defined validation logic

### Derived Fields

Derived fields automatically compute their values based on parent fields:

1. Enable "Derived Field" toggle
2. Select parent fields that the derived field depends on
3. Define a formula or computation logic
4. The field will update automatically when parent fields change

Example: Age field derived from Date of Birth

### Previewing Forms

1. Navigate to **Preview** page
2. Interact with the form as an end user would
3. See real-time validation feedback
4. Test derived field computation
5. Submit the form to see validation results

### Managing Forms

1. Navigate to **My Forms** page
2. View all saved forms with metadata
3. Click "Preview" to test a form
4. Click "Edit" to modify a form
5. Click "Delete" to remove a form

## Project Structure

```
src/
├── components/          # React components
│   ├── FormBuilder.tsx  # Main form creation interface
│   ├── FormPreview.tsx  # Form preview and testing
│   ├── MyForms.tsx      # Form management
│   ├── FieldConfigurator.tsx # Field configuration
│   ├── Navigation.tsx   # App navigation
│   └── Home.tsx         # Landing page
├── store/               # Redux store
│   ├── index.ts         # Store configuration
│   └── formBuilderSlice.ts # Form builder state
├── types/               # TypeScript type definitions
│   └── form.ts          # Form-related types
├── utils/               # Utility functions
│   ├── validation.ts    # Zod validation logic
│   └── localStorage.ts  # localStorage management
├── App.tsx              # Main app component
└── index.tsx            # App entry point
```

## State Management

The application uses Redux Toolkit for state management with the following structure:

```typescript
interface FormBuilderState {
  currentForm: {
    id: string;
    name: string;
    fields: FormField[];
  };
  previewValues: FormValues;
  validationErrors: ValidationErrors;
  savedForms: FormSchema[];
  isLoading: boolean;
  error: string | null;
}
```

## Validation with Zod

The application uses Zod for schema validation:

- Dynamic schema generation based on field configuration
- Real-time validation with error messages
- Type-safe validation rules
- Custom validation support

## Local Storage

Forms are persisted in localStorage with the following structure:

```typescript
interface FormSchema {
  id: string;
  name: string;
  fields: FormField[];
  createdAt: string;
  updatedAt: string;
}
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## License

This project is licensed under the MIT License.

## Technologies Used

- **React 18** - UI library
- **TypeScript** - Type safety
- **Material-UI** - Component library
- **Redux Toolkit** - State management
- **React Router** - Navigation
- **Zod** - Schema validation
- **Create React App** - Build tooling 