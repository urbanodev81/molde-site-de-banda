<script setup>
import { computed, ref, watch } from 'vue';
import { usePage } from '@inertiajs/vue3';
import { Menu, UserCircle2 } from 'lucide-vue-next';
import Sidebar from '@/Components/Painel/Sidebar.vue';
import MenuConta from '@/Components/Painel/MenuConta.vue';
import AppAlert from '@/Components/AppAlert.vue';
import { caixaPwaVisivel } from '@/pwa';

const pagina = usePage();

const menuAberto = ref(false);
const contaAberta = ref(false);

const flash = computed(() => pagina.props.flash ?? {});
const aviso = ref(null);

watch(
    flash,
    (valor) => {
        if (valor?.sucesso) {
            aviso.value = { message: valor.sucesso, type: 'success' };
        } else if (valor?.erro) {
            aviso.value = { message: valor.erro, type: 'danger' };
        }

        if (aviso.value) {
            setTimeout(() => (aviso.value = null), 5000);
        }
    },
    { immediate: true, deep: true },
);
</script>

<template>
    <div class="min-h-screen bg-bg">
        <Sidebar :aberta="menuAberto" @fechar="menuAberto = false" />

        <div class="lg:pl-72">
            <header
                class="sticky top-0 z-30 flex items-center justify-between gap-3 border-b border-line
                       bg-surface/95 px-4 py-3 backdrop-blur sm:px-6"
            >
                <button
                    type="button"
                    class="grid h-11 w-11 place-items-center rounded-md text-fg-muted transition hover:bg-surface-sunken lg:hidden"
                    aria-label="Abrir menu"
                    @click="menuAberto = true"
                >
                    <Menu class="h-5 w-5" aria-hidden="true" />
                </button>

                <div class="min-w-0 flex-1">
                    <slot name="cabecalho" />
                </div>

                <button
                    type="button"
                    class="flex min-h-[44px] items-center gap-2 rounded-md px-3 py-2 text-sm font-medium text-fg-muted transition hover:bg-surface-sunken"
                    aria-label="Abrir menu da conta"
                    @click="contaAberta = true"
                >
                    <UserCircle2 class="h-5 w-5" aria-hidden="true" />
                    <span class="hidden max-w-[10rem] truncate sm:inline">{{ pagina.props.auth?.user?.name }}</span>
                </button>
            </header>

            <!-- pb-32: os botões fixos dos cantos (acessibilidade, relatar problema,
                 "O que achou desta tela?") empilham até ~120 px; sem essa folga
                 o fim da página (último item, botão Salvar) fica embaixo deles. pb-64 enquanto a caixa do PWA está
                 na tela: no celular ela sobe até ~230 px do rodapé (300). -->
            <main
                class="mx-auto w-full max-w-7xl px-4 pt-6 sm:px-6 lg:pt-8"
                :class="caixaPwaVisivel ? 'pb-64' : 'pb-32'"
            >
                <slot />
            </main>
        </div>

        <MenuConta :show="contaAberta" @close="contaAberta = false" />

        <AppAlert
            :show="aviso !== null"
            :message="aviso?.message"
            :type="aviso?.type"
            @close="aviso = null"
        />
    </div>
</template>
