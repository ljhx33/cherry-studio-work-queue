# Cherry Studio Work follow-up queue

Standalone source patch for Cherry Studio **v2.2.3**. It restores the visible follow-up queue in a busy **Pi Durable** Work conversation.

- **Enter** puts the message in the queue above the composer. You can edit or remove the message before it is sent. The next message sends when the foreground task becomes idle.
- **⌘+Enter** on macOS, or the configured steering shortcut on another platform, sends a message immediately to steer the running task.
- The visible queue lives in the Work window. Queued messages can be lost if the window or app exits before they are sent. See the upstream change for the durability trade-off. [Cherry Studio PR #24777](https://github.com/CherryHQ/cherry-studio/pull/24777)

## Apply and build

Get a clean copy of [Cherry Studio v2.2.3](https://github.com/CherryHQ/cherry-studio/tree/v2.2.3). Run these commands from its source directory. Use the absolute path to the patch file in the first line.

```sh
PATCH=/absolute/path/to/cherry-studio-v2.2.3-work-queue.patch
git apply --check "$PATCH"
git apply "$PATCH"
corepack pnpm install --frozen-lockfile
corepack pnpm test:renderer src/renderer/components/composer/variants/__tests__/AgentComposer.test.tsx
```

Build or package the application following the [upstream build guide](https://github.com/CherryHQ/cherry-studio/tree/v2.2.3#readme). To undo the source change, run `git apply --reverse --check "$PATCH"` and then `git apply --reverse "$PATCH"` before rebuilding.

The standalone patch changes the composer send logic and its regression tests. It passed both forward and reverse patch checks against the exact v2.2.3 source. The original implementation passed 144 composer tests before extraction. Later Cherry Studio versions need separate compatibility checks.

## 中文

Cherry Studio 2.2.3 的「工作」页里，Pi Durable 正在执行时，回车会把消息放到输入框上方的可编辑队列，当前任务结束后发送。需要立刻调整任务方向时用 ⌘+回车。应用退出时，尚未发送的队列消息可能丢失。

## License

This unofficial patch follows Cherry Studio’s GNU Affero General Public License v3.0. See [LICENSE](LICENSE) and the [upstream license](https://github.com/CherryHQ/cherry-studio/blob/v2.2.3/LICENSE).
