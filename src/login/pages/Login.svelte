<script lang="ts">
  import PasswordWrapper from '#keycloakify-svelte/login/components/PasswordWrapper.svelte';
  import type { PageProps } from '#keycloakify-svelte/login/pages/PageProps.js';
  import { useState } from '#keycloakify-svelte/tools/useState.js';
  import { kcSanitize } from 'keycloakify/lib/kcSanitize';
  import { getKcClsx } from 'keycloakify/login/lib/kcClsx';
  import { clsx } from 'keycloakify/tools/clsx';
  import { untrack } from 'svelte';
  import type { I18n } from '../i18n';
  import type { KcContext } from '../KcContext';
  import { useScript } from '#keycloakify-svelte/login/pages/Login.useScript.js';
  const {
    kcContext,
    i18n,
    doUseDefaultCss,
    Template,
    classes,
  }: PageProps<Extract<KcContext, { pageId: 'login.ftl' }>, I18n> = $props();
  const { kcClsx } = $derived(
    getKcClsx({
      doUseDefaultCss,
      classes,
    }),
  );

  const {
    social,
    realm,
    url,
    usernameHidden,
    login,
    auth,
    registrationDisabled,
    messagesPerField,
    enableWebAuthnConditionalUI,
    authenticators,
  } = $derived(kcContext);

  const { msg, msgStr } = $derived($i18n);

  const [isLoginButtonDisabled, setIsLoginButtonDisabled] = useState(false);

  const webAuthnButtonId = 'authenticateWebAuthnButton';

  useScript({
    webAuthnButtonId,
    kcContext: untrack(() => kcContext),
    i18n: untrack(() => i18n),
  });
</script>

<Template
  {kcContext}
  {i18n}
  {doUseDefaultCss}
  {classes}
  displayMessage={!messagesPerField.existsError('username', 'password')}
  displayInfo={realm.password && realm.registrationAllowed && !registrationDisabled}
>
  {#snippet headerNode()}
    {@render msg('loginAccountTitle')()}
  {/snippet}

  {#snippet infoNode()}
    <div id="kc-registration-container">
      <div id="kc-registration">
        <span>
          {@render msg('noAccount')()}&nbsp;
          <a
            tabindex={8}
            href={url.registrationUrl}
          >
            {@render msg('doRegister')()}
          </a>
        </span>
      </div>
    </div>
  {/snippet}
  {#snippet socialProvidersNode()}
    {const providers = $derived(social?.providers)}
    {#if realm.password && !!providers && !!providers.length}
      <div
        id="kc-social-providers"
        class={kcClsx('kcFormSocialAccountSectionClass')}
      >
        <hr />
        <h2>{@render msg('identity-provider-login-label')()}</h2>
        <ul class={kcClsx('kcFormSocialAccountListClass', providers.length > 3 && 'kcFormSocialAccountListGridClass')}>
          {#each providers as p (p.providerId)}
            <li>
              <a
                id={`social-${p.alias}`}
                class={kcClsx(
                  'kcFormSocialAccountListButtonClass',
                  providers.length > 3 && 'kcFormSocialAccountGridItem',
                )}
                type="button"
                href={p.loginUrl}
              >
                {#if p.iconClasses}
                  <i
                    class={clsx(kcClsx('kcCommonLogoIdP'), p.iconClasses)}
                    aria-hidden="true"
                  ></i>
                {/if}
                <span class={clsx(kcClsx('kcFormSocialAccountNameClass'), p.iconClasses && 'kc-social-icon-text')}>
                  {@html kcSanitize(p.displayName)}
                </span>
              </a>
            </li>
          {/each}
        </ul>
      </div>
    {/if}
  {/snippet}
  <div id="kc-form">
    <div id="kc-form-wrapper">
      {#if realm.password}
        <form
          id="kc-form-login"
          onsubmit={() => {
            setIsLoginButtonDisabled(true);
            return true;
          }}
          action={url.loginAction}
          method="post"
        >
          {#if !usernameHidden}
            <div class={kcClsx('kcFormGroupClass')}>
              <label
                for="username"
                class={kcClsx('kcLabelClass')}
              >
                {@render (!realm.loginWithEmailAllowed
                  ? msg('username')
                  : !realm.registrationEmailAsUsername
                    ? msg('usernameOrEmail')
                    : msg('email'))()}
              </label>
              <!-- svelte-ignore a11y_autofocus -->
              <input
                tabindex={2}
                id="username"
                class={kcClsx('kcInputClass')}
                name="username"
                value={login.username ?? ''}
                type="text"
                autofocus
                autocomplete={enableWebAuthnConditionalUI ? 'username webauthn' : 'username'}
                aria-invalid={messagesPerField.existsError('username', 'password')}
              />
              {#if messagesPerField.existsError('username', 'password')}
                <span
                  id="input-error"
                  class={kcClsx('kcInputErrorMessageClass')}
                  aria-live="polite"
                >
                  {@html kcSanitize(messagesPerField.getFirstError('username', 'password'))}
                </span>
              {/if}
            </div>
          {/if}

          <div class={kcClsx('kcFormGroupClass')}>
            <label
              for="password"
              class={kcClsx('kcLabelClass')}
            >
              {@render msg('password')()}
            </label>
            <PasswordWrapper
              {kcClsx}
              {i18n}
              passwordInputId="password"
              tabindex={4}
            >
              <input
                tabindex={3}
                id="password"
                class={kcClsx('kcInputClass')}
                name="password"
                type="password"
                autocomplete="current-password"
                aria-invalid={messagesPerField.existsError('username', 'password')}
              />
            </PasswordWrapper>
            {#if usernameHidden && messagesPerField.existsError('username', 'password')}
              <span
                id="input-error"
                class={kcClsx('kcInputErrorMessageClass')}
                aria-live="polite"
              >
                {@html kcSanitize(messagesPerField.getFirstError('username', 'password'))}
              </span>
            {/if}
          </div>

          <div class={kcClsx('kcFormGroupClass', 'kcFormSettingClass')}>
            <div id="kc-form-options">
              {#if realm.rememberMe && !usernameHidden}
                <div class="checkbox">
                  <label>
                    <input
                      tabindex={5}
                      id="rememberMe"
                      name="rememberMe"
                      type="checkbox"
                      checked={!!login.rememberMe}
                    />
                    {@render msg('rememberMe')()}
                  </label>
                </div>
              {/if}
            </div>
            <div class={kcClsx('kcFormOptionsWrapperClass')}>
              {#if realm.resetPasswordAllowed}
                <span>
                  <a
                    tabindex={6}
                    href={url.loginResetCredentialsUrl}
                  >
                    {@render msg('doForgotPassword')()}
                  </a>
                </span>
              {/if}
            </div>
          </div>

          <div
            id="kc-form-buttons"
            class={kcClsx('kcFormGroupClass')}
          >
            <input
              type="hidden"
              id="id-hidden-input"
              name="credentialId"
              value={auth.selectedCredential}
            />
            <input
              tabindex={7}
              disabled={$isLoginButtonDisabled}
              class={kcClsx('kcButtonClass', 'kcButtonPrimaryClass', 'kcButtonBlockClass', 'kcButtonLargeClass')}
              name="login"
              id="kc-login"
              type="submit"
              value={msgStr('doLogIn')}
            />
          </div>
        </form>
      {/if}
    </div>
  </div>
  {#if enableWebAuthnConditionalUI}
    <form
      id="webauth"
      action={url.loginAction}
      method="post"
    >
      <input
        type="hidden"
        id="clientDataJSON"
        name="clientDataJSON"
      />
      <input
        type="hidden"
        id="authenticatorData"
        name="authenticatorData"
      />
      <input
        type="hidden"
        id="signature"
        name="signature"
      />
      <input
        type="hidden"
        id="credentialId"
        name="credentialId"
      />
      <input
        type="hidden"
        id="userHandle"
        name="userHandle"
      />
      <input
        type="hidden"
        id="error"
        name="error"
      />
    </form>

    {#if authenticators !== undefined && authenticators.authenticators.length !== 0}
      <form
        id="authn_select"
        class={kcClsx('kcFormClass')}
      >
        {#each authenticators.authenticators as authenticator (authenticator.credentialId)}
          <input
            type="hidden"
            name="authn_use_chk"
            readOnly
            value={authenticator.credentialId}
          />
        {/each}
      </form>
    {/if}
    <br />

    <input
      id={webAuthnButtonId}
      type="button"
      class={kcClsx('kcButtonClass', 'kcButtonDefaultClass', 'kcButtonBlockClass', 'kcButtonLargeClass')}
      value={msgStr('passkey-doAuthenticate')}
    />
  {/if}
</Template>
