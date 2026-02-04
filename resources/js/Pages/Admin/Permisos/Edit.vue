<template>
    <AuthLayout>
        <div class="max-w-2xl mx-auto space-y-6">
            <!-- Header -->
            <div class="flex items-center justify-between">
                <div>
                    <h1 class="text-3xl font-bold text-gray-900">Editar Permiso</h1>
                    <p class="mt-1 text-sm text-gray-600">Modifica el permiso "{{ permiso.clave }}"</p>
                </div>
                <a :href="route('admin.permisos.index')" class="inline-flex items-center px-4 py-2 border border-gray-300 shadow-sm text-sm font-medium rounded-md text-gray-700 bg-white hover:bg-gray-50">
                    <svg class="w-5 h-5 mr-2" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 19l-7-7m0 0l7-7m-7 7h18" />
                    </svg>
                    Volver
                </a>
            </div>

            <!-- Formulario -->
            <form @submit.prevent="submit" class="bg-white shadow rounded-lg">
                <div class="p-6 space-y-6">
                    <!-- Clave -->
                    <div>
                        <label for="clave" class="block text-sm font-medium text-gray-700">
                            Clave del Permiso <span class="text-red-500">*</span>
                        </label>
                        <input
                            v-model="form.clave"
                            id="clave"
                            type="text"
                            required
                            maxlength="100"
                            placeholder="ej: usuarios.crear, roles.editar"
                            class="mt-1 block w-full rounded-md border-gray-300 shadow-sm focus:border-primary focus:ring-primary sm:text-sm"
                            :class="{ 'border-red-500': errors.clave }"
                        />
                        <p class="mt-1 text-sm text-gray-500">Use puntos para separar niveles (ej: modulo.accion)</p>
                        <p v-if="errors.clave" class="mt-1 text-sm text-red-600">{{ errors.clave }}</p>
                    </div>

                    <!-- Descripción -->
                    <div>
                        <label for="descripcion" class="block text-sm font-medium text-gray-700">
                            Descripción
                        </label>
                        <textarea
                            v-model="form.descripcion"
                            id="descripcion"
                            rows="3"
                            placeholder="Describe qué permite hacer este permiso..."
                            class="mt-1 block w-full rounded-md border-gray-300 shadow-sm focus:border-primary focus:ring-primary sm:text-sm"
                            :class="{ 'border-red-500': errors.descripcion }"
                        ></textarea>
                        <p v-if="errors.descripcion" class="mt-1 text-sm text-red-600">{{ errors.descripcion }}</p>
                    </div>
                </div>

                <!-- Botones de Acción -->
                <div class="bg-gray-50 px-6 py-4 flex justify-end gap-3 rounded-b-lg">
                    <a
                        :href="route('admin.permisos.index')"
                        class="px-4 py-2 border border-gray-300 rounded-md text-sm font-medium text-gray-700 hover:bg-gray-50"
                    >
                        Cancelar
                    </a>
                    <button
                        type="submit"
                        :disabled="processing"
                        class="px-4 py-2 bg-primary border border-transparent rounded-md text-sm font-medium text-white hover:bg-blue-700 disabled:opacity-50"
                    >
                        {{ processing ? 'Guardando...' : 'Actualizar Permiso' }}
                    </button>
                </div>
            </form>
        </div>
    </AuthLayout>
</template>

<script setup>
import { reactive, ref } from 'vue';
import { router } from '@inertiajs/vue3';
import AuthLayout from '@/Layouts/AuthLayout.vue';

const props = defineProps({
    permiso: Object,
});

const form = reactive({
    clave: props.permiso.clave,
    descripcion: props.permiso.descripcion || '',
});

const errors = ref({});
const processing = ref(false);

function submit() {
    processing.value = true;
    errors.value = {};

    router.put(route('admin.permisos.update', props.permiso.id), form, {
        onSuccess: () => {
            // Redirige automáticamente
        },
        onError: (err) => {
            errors.value = err;
            processing.value = false;
        },
        onFinish: () => {
            processing.value = false;
        },
    });
}
</script>