## react-lift

[Source](https://github.com/marionebl/interview-questions/tree/master/react-lift)

<details>
<summary>Reference</summary>

```ts
import * as React from "react";

class ComponentA extends React.Component<{ count?: number }> {
  public render(): JSX.Element | null {
    return (
      <div>
        This should display the click count:
        <output data-testid="output">{this.props.count}</output>
      </div>
    );
  }
}

class ComponentB extends React.Component<{
  onClick: React.MouseEventHandler<HTMLElement>;
  count: number;
}> {
  public render(): JSX.Element | null {
    return (
      <button type="button" data-testid="input" onClick={this.props.onClick}>
        count: <span data-testid="input-client-x">{this.props.count}</span>
      </button>
    );
  }
}

export class ReactLift extends React.Component<unknown, { count?: number }> {
  public readonly state = {
    count: 0
  };

  public render() {
    return (
      <>
        <ComponentA count={this.state.count}/>
        <ComponentB
          onClick={() => this.setState((state) => ({ count: state.count + 1 }))}
          count={this.state.count}
        />
      </>
    );
  }
}
```

</details>

## tolowercase

[Source](https://github.com/marionebl/interview-questions/tree/master/tolowercase)

<details>
<summary>Reference</summary>

```ts
// implement A-Z => a-z without String.prototype.toLowerCase
export function tolowercase(input: string): string {
    return input.split('').map(lower).join('');
}

const chars = {
  'A': 'a',
  'B': 'b',
  'C': 'c',
  'D': 'd',
  'E': 'e',
  'F': 'f',
  'G': 'g',
  'H': 'h',
  'I': 'i',
  'J': 'j',
  'K': 'k',
  'L': 'l',
  'M': 'm',
  'N': 'n',
  'O': 'o',
  'P': 'p',
  'Q': 'q',
  'R': 'r',
  'S': 's',
  'T': 't',
  'U': 'u',
  'V': 'v',
  'W': 'w',
  'X': 'x',
  'Y': 'y',
  'Z': 'z'
}

function lower(char: string): string {
    if (chars.hasOwnProperty(char)) {
        return chars[char];
    } else {
        return char;
    }
}
```

</details>

## throttle

[Source](https://github.com/marionebl/interview-questions/tree/master/throttle)

<details>
<summary>Reference</summary>

```ts
export interface Fn {
    (arg?: unknown, ...rest: unknown[]): Promise<unknown>;
}

export function throttle<T extends Fn>(fn: T, concurrency: number): Fn {
    const inflight = [];

    return async (...args) => {
        if (inflight.length >= concurrency) {
            const item = await Promise.race(inflight);
            inflight.splice(item.index, 1);
        }

        const item = {
            index: inflight.length - 1,
            promise: fn(...args)
        };
    
        inflight.push(item);

        return await item.promise;
    };
}
```

</details>