# retirement-ui-shortcut-cheatsheet

Standalone Angular component that shows a keyboard-shortcut reference
card. Opens on `?` (keyboard), closes on Esc or backdrop click. No
dependencies beyond `@angular/core`.

Extracted from [`retirement-dashboard-angular`](https://github.com/justice8096/retirement-dashboard-angular).

## License

**[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/)**
— public-domain dedication, no rights reserved, no attribution
required. Do whatever you want with it.

## Install

Drop `shortcut-cheatsheet.component.ts` into your project. Tested with
Angular 21; any version supporting standalone components + signals
should work.

## Usage

Pass your shortcut list as an input and mount it conditionally:

```ts
import { ShortcutCheatsheetComponent } from './shortcut-cheatsheet.component';

@Component({
  imports: [ShortcutCheatsheetComponent],
  template: `
    @if (showHelp()) {
      <app-shortcut-cheatsheet
        [shortcuts]="shortcuts"
        (close)="showHelp.set(false)">
      </app-shortcut-cheatsheet>
    }
  `,
})
export class ShellComponent {
  readonly showHelp = signal(false);
  readonly shortcuts = [
    { key: '?',        description: 'Toggle shortcut cheat sheet' },
    { key: 'Ctrl+K',   description: 'Open command palette' },
    { key: 'g then l', description: 'Go to locations' },
  ];
}
```

## Why

Accessible apps benefit from surfacing their keyboard vocabulary to
users who can't remember everything (or who just arrived). A modal
cheat sheet is a lightweight alternative to a full help system.
