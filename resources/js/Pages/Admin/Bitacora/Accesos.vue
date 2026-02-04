<template>
    <AuthLayout>
        <div class="space-y-6">
            <!-- Header -->
            <div class="flex justify-between items-center">
                <div>
                    <h1 class="text-3xl font-bold text-gray-900">Bitácora de Accesos</h1>
                    <p class="mt-1 text-sm text-gray-600">Registro de intentos de acceso al sistema</p>
                </div>
                <a :href="route('admin.bitacora.export-accesos')" 
                   class="inline-flex items-center px-4 py-2 bg-primary text-white rounded-lg hover:bg-blue-700 transition">
                    <svg class="w-5 h-5 mr-2" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 10v6m0 0l-3-3m3 3l3-3m2 8H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z" />
                    </svg>
                    Exportar CSV
                </a>
            </div>

            <!-- Filtros -->
            <div class="bg-white shadow rounded-lg p-6">
                <form @submit.prevent="applyFilters" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-5 gap-4">
                    <!-- Búsqueda -->
                    <div>
                        <label class="block text-sm font-medium text-gray-700 mb-2">Buscar Email</label>
                        <input 
                            v-model="form.search" 
                            type="text" 
                            placeholder="Buscar por email..."
                            class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:ring-primary focus:border-primary"
                        />
                    </div>

                    <!-- Evento -->
                    <div>
                        <label class="block text-sm font-medium text-gray-700 mb-2">Evento</label>
                        <select 
                            v-model="form.evento"
                            class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:ring-primary focus:border-primary"
                        >
                            <option value="">Todos</option>
                            <option v-for="evento in eventos" :key="evento" :value="evento">{{ evento }}</option>
                        </select>
                    </div>

                    <!-- Éxito -->
                    <div>
                        <label class="block text-sm font-medium text-gray-700 mb-2">Estado</label>
                        <select 
                            v-model="form.exito"
                            class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:ring-primary focus:border-primary"
                        >
                            <option value="">Todos</option>
                            <option value="si">Exitosos</option>
                            <option value="no">Fallidos</option>
                        </select>
                    </div>

                    <!-- Fecha Desde -->
                    <div>
                        <label class="block text-sm font-medium text-gray-700 mb-2">Desde</label>
                        <input 
                            v-model="form.fecha_desde" 
                            type="date"
                            class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:ring-primary focus:border-primary"
                        />
                    </div>

                    <!-- Fecha Hasta -->
                    <div>
                        <label class="block text-sm font-medium text-gray-700 mb-2">Hasta</label>
                        <input 
                            v-model="form.fecha_hasta" 
                            type="date"
                            class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:ring-primary focus:border-primary"
                        />
                    </div>

                    <!-- Botones -->
                    <div class="lg:col-span-5 flex gap-2">
                        <button 
                            type="submit"
                            class="px-4 py-2 bg-primary text-white rounded-lg hover:bg-blue-700 transition"
                        >
                            Aplicar Filtros
                        </button>
                        <button 
                            type="button"
                            @click="clearFilters"
                            class="px-4 py-2 bg-gray-200 text-gray-700 rounded-lg hover:bg-gray-300 transition"
                        >
                            Limpiar
                        </button>
                    </div>
                </form>
            </div>

            <!-- Tabla -->
            <div class="bg-white shadow rounded-lg overflow-hidden">
                <div class="overflow-x-auto">
                    <table class="min-w-full divide-y divide-gray-200">
                        <thead class="bg-gray-50">
                            <tr>
                                <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">ID</th>
                                <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Email</th>
                                <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Evento</th>
                                <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Estado</th>
                                <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">IP</th>
                                <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Fecha</th>
                                <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Detalle</th>
                            </tr>
                        </thead>
                        <tbody class="bg-white divide-y divide-gray-200">
                            <tr v-for="acceso in accesos.data" :key="acceso.id" class="hover:bg-gray-50">
                                <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-900">
                                    {{ acceso.id }}
                                </td>
                                <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-900">
                                    {{ acceso.email_intentado || 'N/A' }}
                                </td>
                                <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-500">
                                    {{ acceso.evento }}
                                </td>
                                <td class="px-6 py-4 whitespace-nowrap">
                                    <span 
                                        :class="acceso.exito ? 'bg-green-100 text-green-800' : 'bg-red-100 text-red-800'" 
                                        class="px-2 inline-flex text-xs leading-5 font-semibold rounded-full"
                                    >
                                        {{ acceso.exito ? 'Éxito' : 'Fallido' }}
                                    </span>
                                </td>
                                <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-500">
                                    {{ acceso.ip || 'N/A' }}
                                </td>
                                <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-500">
                                    {{ formatDate(acceso.created_at) }}
                                </td>
                                <td class="px-6 py-4 text-sm text-gray-500">
                                    <button 
                                        @click="showDetails(acceso)"
                                        class="text-primary hover:text-blue-700"
                                    >
                                        Ver detalle
                                    </button>
                                </td>
                            </tr>
                            <tr v-if="accesos.data.length === 0">
                                <td colspan="7" class="px-6 py-4 text-center text-sm text-gray-500">
                                    No se encontraron registros
                                </td>
                            </tr>
                        </tbody>
                    </table>
                </div>

                <!-- Paginación -->
                <div v-if="accesos.data.length > 0" class="bg-white px-4 py-3 border-t border-gray-200 sm:px-6">
                    <div class="flex items-center justify-between">
                        <div class="text-sm text-gray-700">
                            Mostrando 
                            <span class="font-medium">{{ accesos.from }}</span>
                            a 
                            <span class="font-medium">{{ accesos.to }}</span>
                            de 
                            <span class="font-medium">{{ accesos.total }}</span>
                            resultados
                        </div>
                        <div class="flex gap-2">
                            <a 
                                v-for="link in accesos.links" 
                                :key="link.label"
                                :href="link.url"
                                :class="[
                                    'px-3 py-2 text-sm rounded-lg',
                                    link.active ? 'bg-primary text-white' : 'bg-white text-gray-700 hover:bg-gray-50',
                                    !link.url ? 'opacity-50 cursor-not-allowed' : ''
                                ]"
                                v-html="link.label"
                            />
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <!-- Modal de Detalles -->
        <div v-if="showModal" class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50" @click="showModal = false">
            <div class="bg-white rounded-lg p-6 max-w-2xl w-full mx-4" @click.stop>
                <div class="flex justify-between items-center mb-4">
                    <h3 class="text-lg font-bold text-gray-900">Detalles del Acceso</h3>
                    <button @click="showModal = false" class="text-gray-400 hover:text-gray-600">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
                        </svg>
                    </button>
                </div>
                <div v-if="selectedAcceso" class="space-y-3">
                    <div class="grid grid-cols-2 gap-4">
                        <div>
                            <p class="text-sm font-medium text-gray-500">ID</p>
                            <p class="text-sm text-gray-900">{{ selectedAcceso.id }}</p>
                        </div>
                        <div>
                            <p class="text-sm font-medium text-gray-500">Email</p>
                            <p class="text-sm text-gray-900">{{ selectedAcceso.email_intentado || 'N/A' }}</p>
                        </div>
                        <div>
                            <p class="text-sm font-medium text-gray-500">Evento</p>
                            <p class="text-sm text-gray-900">{{ selectedAcceso.evento }}</p>
                        </div>
                        <div>
                            <p class="text-sm font-medium text-gray-500">Estado</p>
                            <span 
                                :class="selectedAcceso.exito ? 'bg-green-100 text-green-800' : 'bg-red-100 text-red-800'" 
                                class="px-2 inline-flex text-xs leading-5 font-semibold rounded-full"
                            >
                                {{ selectedAcceso.exito ? 'Éxito' : 'Fallido' }}
                            </span>
                        </div>
                        <div>
                            <p class="text-sm font-medium text-gray-500">IP</p>
                            <p class="text-sm text-gray-900">{{ selectedAcceso.ip || 'N/A' }}</p>
                        </div>
                        <div>
                            <p class="text-sm font-medium text-gray-500">Fecha</p>
                            <p class="text-sm text-gray-900">{{ formatDate(selectedAcceso.created_at) }}</p>
                        </div>
                        <div class="col-span-2">
                            <p class="text-sm font-medium text-gray-500">User Agent</p>
                            <p class="text-sm text-gray-900 break-all">{{ selectedAcceso.user_agent || 'N/A' }}</p>
                        </div>
                        <div class="col-span-2">
                            <p class="text-sm font-medium text-gray-500">Detalle</p>
                            <p class="text-sm text-gray-900">{{ selectedAcceso.detalle || 'Sin detalles' }}</p>
                        </div>
                        <div v-if="selectedAcceso.meta_json" class="col-span-2">
                            <p class="text-sm font-medium text-gray-500">Metadata</p>
                            <pre class="text-xs text-gray-900 bg-gray-50 p-2 rounded mt-1 overflow-x-auto">{{ JSON.stringify(selectedAcceso.meta_json, null, 2) }}</pre>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </AuthLayout>
</template>

<script setup>
import { ref, reactive } from 'vue';
import { router } from '@inertiajs/vue3';
import AuthLayout from '@/Layouts/AuthLayout.vue';

const props = defineProps({
    accesos: Object,
    eventos: Array,
    filters: Object,
});

const form = reactive({
    search: props.filters?.search || '',
    evento: props.filters?.evento || '',
    exito: props.filters?.exito || '',
    fecha_desde: props.filters?.fecha_desde || '',
    fecha_hasta: props.filters?.fecha_hasta || '',
});

const showModal = ref(false);
const selectedAcceso = ref(null);

function applyFilters() {
    router.get(route('admin.bitacora.accesos'), form, {
        preserveState: true,
        preserveScroll: true,
    });
}

function clearFilters() {
    form.search = '';
    form.evento = '';
    form.exito = '';
    form.fecha_desde = '';
    form.fecha_hasta = '';
    applyFilters();
}

function formatDate(date) {
    return new Date(date).toLocaleString('es-MX', {
        year: 'numeric',
        month: 'short',
        day: 'numeric',
        hour: '2-digit',
        minute: '2-digit',
        second: '2-digit'
    });
}

function showDetails(acceso) {
    selectedAcceso.value = acceso;
    showModal.value = true;
}
</script>