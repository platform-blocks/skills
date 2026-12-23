# plocks custom components — patterns

## A complete component: `Callout`

It uses the factory, the short layout props, the Styles API, variant roles,
tokens, a translated label and accessibility props.

```tsx
import React from 'react';
import { Pressable, View, type ViewStyle } from 'react-native';
import {
  a11yProps, factory, resolveRadius, resolveSpacing, resolveVariantRoles, Text,
  useI18n, useSlotStyles, useStyleProps, useTheme,
  type BaseProps, type RadiusValue, type StylesApiProps,
} from '@plocks/ui';

export type CalloutStylesNames = 'root' | 'title' | 'body' | 'dismiss';

export interface CalloutProps extends BaseProps, StylesApiProps<CalloutStylesNames, CalloutProps> {
  title: string;
  children?: React.ReactNode;
  variant?: 'filled' | 'light' | 'outline';
  color?: string;
  radius?: RadiusValue;
  onDismiss?: () => void;
  /** Accessible name of the dismiss button. Defaults to the translated `callout.dismiss`. */
  dismissLabel?: string;
}

export const Callout = factory<{ props: CalloutProps; ref: View }>(
  (props, ref) => {
    const {
      title,
      children,
      variant = 'light',
      color = 'primary',
      radius = 'md',
      onDismiss,
      dismissLabel,
      style,
      testID,
      styles,
    } = props;

    const theme = useTheme();
    const { t } = useI18n();
    const layout = useStyleProps(props);
    const slots = useSlotStyles<CalloutStylesNames, CalloutProps>('Callout', styles, props);
    const roles = resolveVariantRoles(theme, { variant, color });

    const root: ViewStyle = {
      padding: resolveSpacing(theme, 'md'),
      borderRadius: resolveRadius(theme, radius),
      borderWidth: 1,
      backgroundColor: roles.fill,
      borderColor: roles.border,
    };

    return (
      <View ref={ref} testID={testID} style={[root, slots.root, layout, style]} {...a11yProps({ role: 'alert' })}>
        <Text fw="semibold" style={[{ color: roles.text }, slots.title]}>
          {title}
        </Text>
        {children ? <Text style={[{ color: roles.text }, slots.body]}>{children}</Text> : null}
        {onDismiss ? (
          <Pressable
            onPress={onDismiss}
            style={[{ alignSelf: 'flex-end' }, slots.dismiss]}
            {...a11yProps({ role: 'button', label: dismissLabel ?? t('callout.dismiss') })}
          >
            <Text style={{ color: roles.text }}>×</Text>
          </Pressable>
        ) : null}
      </View>
    );
  },
  { displayName: 'Callout' }
);
```

## Configuring it from the theme

```tsx
import { Button, createTheme, PlocksProvider } from '@plocks/ui';
import { Callout } from './Callout';

const theme = createTheme({
  components: {
    Callout: Callout.extend({
      defaultProps: { radius: 'xl', variant: 'outline' },
      styles: { root: { borderWidth: 2 } },
    }),
    Button: Button.extend({ defaultProps: { radius: 'xl' } }),
  },
});

export function App() {
  return (
    <PlocksProvider
      theme={theme}
      i18nResources={{ en: { translation: { callout: { dismiss: 'Dismiss message' } } } }}
    >
      <Callout title="Saved" />
      <Callout title="Square" radius={0} styles={{ root: { borderWidth: 4 } }} />
      <Callout title="Tablet and up" visibleFrom="md" />
    </PlocksProvider>
  );
}
```

The first callout takes the theme's radius, variant and border width. The
second overrides the radius at the call site and the border width through its
own `styles`. The third renders only from the `md` breakpoint up.

## A preset with `withProps`

```tsx
import { Callout } from './Callout';

export const WarningCallout = Callout.withProps({ color: 'warning', title: 'Heads up' });

// title and color are now optional
<WarningCallout />
```

## Theme defaults without the factory

```tsx
import { createTheme, Text, useProps } from '@plocks/ui';

interface TagProps {
  label: string;
  tone?: 'info' | 'warning';
}

const TAG_DEFAULTS = { tone: 'info' } as const;

export function Tag(props: TagProps) {
  const { label, tone } = useProps('Tag', TAG_DEFAULTS, props);
  return <Text>{`${label}: ${tone}`}</Text>;
}

export const theme = createTheme({
  components: { Tag: { defaultProps: { tone: 'warning' } } },
});
```

## Visibility in a component written without the factory

```tsx
import { View } from 'react-native';
import { useVisibility, type VisibilityProps } from '@plocks/ui';

interface SidebarProps extends VisibilityProps {
  children: React.ReactNode;
}

export function Sidebar({ children, ...visibility }: SidebarProps) {
  const visible = useVisibility(visibility);
  if (!visible) return null;
  return <View>{children}</View>;
}
```
