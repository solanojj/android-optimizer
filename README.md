# android-optimizer

A [Claude Code](https://claude.com/claude-code) plugin that diagnoses a slow Android phone or tablet over ADB and optimizes it **asking before every change**. Everything is reversible and needs no root.

[Português](#português) · [English](#english)

---

## English

### What it does

1. **Connects** over ADB and walks you through USB debugging, cable and driver problems.
2. **Diagnoses** (read-only): Android/skin version, free RAM, swap, storage, CPU idle, the heaviest processes, enabled packages.
3. **Classifies** enabled packages with a [curated catalog](skills/android-optimizer/catalog.md) (Samsung One UI, Google, Xiaomi/HyperOS, Motorola, preloads, carriers) as `safe`, `optional` or `keep`.
4. **Asks** what to disable, uninstall-for-user or delete, group by group, saying which feature goes away.
5. **Applies** only what you approved, logs each change with its revert command, then reboots and measures again (only if you agree).
6. **Reverts** anything on request.

The `keep` list is never offered: calls, lock screen, keyboard, Play services, updates.

### Requirements

- Claude Code
- [Android platform-tools](https://developer.android.com/tools/releases/platform-tools) (`adb`)
- USB debugging enabled on the device

### Install

```
/plugin marketplace add solanojj/android-optimizer
/plugin install android-optimizer@android-optimizer
```

Then plug in the device and ask, for example: *"my tablet got slow after updates, optimize it"*, or run `/android-optimizer:android-optimizer`.

### Undo

Every session writes `android-optimizer-<serial>-<date>.md` in the working folder with a revert command per change. Typical ones:

```
adb shell pm enable <package>
adb shell cmd package install-existing <package>
```

Without a computer: Settings → Apps → filter → Show system apps → the app → Enable.

### Results (Galaxy Tab S6 Lite, Android 13)

| | before | after |
|---|---|---|
| RAM available | ~870 MB | ~1.1 GB |
| Swap used | 1.7 GB | 1.05 GB |
| Storage used | 72% | 61% |

### Disclaimer

Disabling system packages can remove features you use. The agent asks first and keeps a log, but you decide what to change. Use at your own risk.

---

## Português

### O que faz

1. **Conecta** via ADB e ajuda com depuração USB, cabo e driver.
2. **Diagnostica** (só leitura): versão do Android/One UI, RAM livre, swap, armazenamento, CPU ociosa, processos mais pesados e pacotes ativos.
3. **Classifica** os pacotes com um [catálogo](skills/android-optimizer/catalog.md) (Samsung One UI, Google, Xiaomi/HyperOS, Motorola, apps pré-instalados, operadoras) em `safe`, `optional` ou `keep`.
4. **Pergunta** o que desativar, desinstalar ou excluir, grupo por grupo, dizendo qual recurso some.
5. **Aplica** só o que você aprovou, registra cada mudança com o comando para desfazer, reinicia e mede de novo (se você concordar).
6. **Reverte** qualquer mudança quando você pedir.

### Requisitos

- Claude Code
- [Android platform-tools](https://developer.android.com/tools/releases/platform-tools) (`adb`)
- Depuração USB ativada no aparelho

### Instalação

```
/plugin marketplace add solanojj/android-optimizer
/plugin install android-optimizer@android-optimizer
```

Conecte o aparelho e peça, por exemplo: *"meu tablet ficou lento depois das atualizações, otimiza ele"*, ou rode `/android-optimizer:android-optimizer`.

### Desfazer

Cada sessão grava `android-optimizer-<serial>-<data>.md` na pasta de trabalho, com o comando para reverter cada mudança. Sem computador: Configurações → Apps → filtro → Mostrar apps do sistema → o app → Ativar.

### Aviso

Desativar pacotes do sistema pode remover recursos que você usa. O agente pergunta antes e registra tudo, mas a decisão é sua. Use por sua conta e risco.

## License

MIT
