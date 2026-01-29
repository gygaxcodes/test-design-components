# Login Form

> Standard authentication form for user sign-in.

## Preview

<!-- Export from Figma or create mockup -->
*Add preview image*

---

## When to Use

- User authentication pages
- Modal login dialogs
- Embedded login sections

## When NOT to Use

- Registration (use Sign Up pattern instead)
- Password-only re-authentication (use simpler verification pattern)
- SSO-only flows (use SSO pattern)

---

## Components Used

| Component | Variant | Configuration |
|-----------|---------|---------------|
| TextInput | default | type="email", required |
| TextInput | password | showToggle, required |
| Button | primary | type="submit", fullWidth |
| Button | ghost | For "Forgot password" |
| Checkbox | default | For "Remember me" |
| Divider | text | "or" for social login |
| Button | outline | Social login buttons |
| Link | default | For "Sign up" |

---

## Layout Structure

```
┌─────────────────────────────────────────┐
│              [Logo/Brand]               │
│                                         │
│           Welcome back                  │  ← Heading (h1)
│     Sign in to your account            │  ← Subheading
│                                         │
│  ┌───────────────────────────────────┐ │
│  │  Email address                     │ │  ← Label
│  │  ┌─────────────────────────────┐  │ │
│  │  │ you@example.com             │  │ │  ← Input
│  │  └─────────────────────────────┘  │ │
│  └───────────────────────────────────┘ │
│                                         │
│  ┌───────────────────────────────────┐ │
│  │  Password                          │ │
│  │  ┌─────────────────────────────┐  │ │
│  │  │ ••••••••            [👁]    │  │ │  ← Password + toggle
│  │  └─────────────────────────────┘  │ │
│  └───────────────────────────────────┘ │
│                                         │
│  ☐ Remember me      Forgot password?   │  ← Checkbox + Link
│                                         │
│  ┌───────────────────────────────────┐ │
│  │           Sign in                  │ │  ← Primary button
│  └───────────────────────────────────┘ │
│                                         │
│  ──────────── or ────────────          │  ← Divider
│                                         │
│  ┌───────────────────────────────────┐ │
│  │  [G]  Continue with Google         │ │  ← Social button
│  └───────────────────────────────────┘ │
│                                         │
│    Don't have an account? Sign up      │  ← Footer link
│                                         │
└─────────────────────────────────────────┘
```

### Spacing

| Area | Token | Value |
|------|-------|-------|
| Form container padding | `cardPadding.md` | 24px |
| Between form fields | `formGap` | 16px |
| Heading to form | `space.6` | 24px |
| Remember/forgot row gap | `space.4` | 16px |
| Button to divider | `space.6` | 24px |
| Divider to social buttons | `space.6` | 24px |
| Social buttons gap | `space.3` | 12px |
| To footer text | `space.6` | 24px |

### Dimensions

| Property | Value |
|----------|-------|
| Form max-width | 400px |
| Horizontal alignment | Center |
| Input size | `md` (40px height) |
| Button size | `md`, fullWidth |

---

## Responsive Behavior

| Breakpoint | Changes |
|------------|---------|
| Mobile (<640px) | Full viewport width, 16px horizontal padding |
| Tablet+ (≥640px) | Centered card, 400px max-width |

---

## Content Guidelines

### Required Elements
- Email input with label
- Password input with label and toggle
- Primary submit button
- Link to registration

### Optional Elements
- Logo/brand
- Heading and subheading
- "Remember me" checkbox
- "Forgot password" link
- Social login options
- Divider between login methods

### Copy Guidelines

| Element | Example | Notes |
|---------|---------|-------|
| Heading | "Welcome back" or "Sign in" | Keep short, friendly |
| Subheading | "Sign in to your account" | Optional context |
| Email label | "Email address" | Standard label |
| Password label | "Password" | Standard label |
| Submit button | "Sign in" | Action-oriented verb |
| Forgot link | "Forgot password?" | Question format |
| Footer | "Don't have an account? Sign up" | Clear call to action |

---

## Validation

### Field Validation

| Field | Rules | Error Message |
|-------|-------|---------------|
| Email | Required, valid email format | "Enter a valid email address" |
| Password | Required, min 8 characters | "Password must be at least 8 characters" |

### Validation Timing
- Validate on blur (when user leaves field)
- Re-validate on change after error shown
- Show inline errors below each field

### Form-Level Errors
- Display above form or below submit button
- Use Alert component with `error` variant
- Example: "Invalid email or password. Please try again."

---

## States

### Default
- Empty form fields
- Submit button enabled
- No validation messages

### Filling
- User typing in fields
- No validation until blur

### Validation Error
- Red border on invalid field
- Error message below field
- Submit still enabled

### Submitting
- Submit button shows loading spinner
- All inputs disabled
- Button text: "Signing in..."

### Error (server)
- Alert shown with error message
- Form re-enabled
- Password field cleared
- Focus returns to email field

### Success
- Redirect to dashboard/destination
- Optional success toast

---

## Accessibility

| Requirement | Implementation |
|-------------|----------------|
| Labels | Every input has visible `<label>` |
| Errors | `aria-invalid="true"` + `aria-describedby` pointing to error |
| Required | `required` attribute + visual * indicator |
| Focus order | Logical tab order: email → password → remember → forgot → submit |
| Password toggle | Button with `aria-label="Show password"/"Hide password"` |
| Form submission | Announce errors via live region |
| Social buttons | Include service name in accessible label |

---

## Code Example

```jsx
function LoginForm() {
  const [isLoading, setIsLoading] = useState(false);
  const [error, setError] = useState(null);

  const handleSubmit = async (e) => {
    e.preventDefault();
    setIsLoading(true);
    setError(null);
    
    try {
      await signIn(email, password);
      router.push('/dashboard');
    } catch (err) {
      setError('Invalid email or password');
    } finally {
      setIsLoading(false);
    }
  };

  return (
    <div className="login-container">
      <div className="login-header">
        <Logo />
        <h1>Welcome back</h1>
        <p>Sign in to your account</p>
      </div>

      {error && (
        <Alert variant="error">{error}</Alert>
      )}

      <form onSubmit={handleSubmit}>
        <TextInput
          label="Email address"
          type="email"
          placeholder="you@example.com"
          required
          autoComplete="email"
        />

        <TextInput
          label="Password"
          type="password"
          showToggle
          required
          autoComplete="current-password"
        />

        <div className="login-options">
          <Checkbox label="Remember me" />
          <Link href="/forgot-password">Forgot password?</Link>
        </div>

        <Button
          type="submit"
          variant="primary"
          fullWidth
          isLoading={isLoading}
        >
          Sign in
        </Button>
      </form>

      <Divider text="or" />

      <Button
        variant="outline"
        fullWidth
        leftIcon={<GoogleIcon />}
        onClick={handleGoogleLogin}
      >
        Continue with Google
      </Button>

      <p className="login-footer">
        Don't have an account?{' '}
        <Link href="/signup">Sign up</Link>
      </p>
    </div>
  );
}
```

---

## Related Patterns

- **Sign Up Form** — Registration pattern
- **Forgot Password** — Password reset flow
- **Two-Factor Auth** — 2FA verification step
- **SSO Login** — Enterprise single sign-on

---

## Changelog

| Version | Change |
|---------|--------|
| 0.1.0 | Initial draft |
