# CoroutineUtility

## Description

`CoroutineUtility` is a minimal singleton `MonoBehaviour` that lets static classes run coroutines without needing their own `MonoBehaviour` instance.

When first accessed, it creates a hidden, persistent GameObject.

## Static Properties

- `public static CoroutineUtility Instance { get; }`  
  Lazy-initialized singleton:
  - If no instance exists, creates a new GameObject named `"CoroutineUtility"`.
  - Adds `CoroutineUtility` component.
  - Calls `DontDestroyOnLoad` on the GameObject.

## Public Methods

- `public void RunCoroutine(IEnumerator coroutine)`  
  Starts a coroutine by calling `StartCoroutine(coroutine)` on the singleton component.

## Usage Example

In a static class:
```C#
    public static class MyStaticAPI
    {
        public static void DoSomethingAsync()
        {
            CoroutineUtility.Instance.RunCoroutine(DoSomethingCoroutine());
        }

        private static IEnumerator DoSomethingCoroutine()
        {
            // async work
            yield return null;
        }
    }
```