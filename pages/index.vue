<template>
  <v-row justify="center">
    <v-col cols="12">
      <v-text-field
        v-model="search"
        label="Search customers"
        prepend-inner-icon="mdi-magnify"
        outlined
        dense
        class="mb-4"
      ></v-text-field>

      <!-- Data Table -->
       <v-card>
        <v-toolbar color="light pink" elevation="0">
          <v-toolbar-title> List of Customers</v-toolbar-title>
           <v-spacer> </v-spacer>
          <v-btn color="blue" @click="createDialog = !createDialog "><v-icon left >mdi-plus</v-icon> Create </v-btn>

        </v-toolbar>
        <v-divider></v-divider>
      <v-data-table
        :headers="headers"
        :items="filteredCustomers"
        :items-per-page="itemsPerPage"
        class="elevation-1"
        :loading="loading"
        loading-text="Loading... Please wait"

      >
        <!-- Profile Picture -->
        <template v-slot:item.profilePicture="{ item }">
          <v-avatar size="60">
            <v-img
              :src="item.profilePicture"
              lazy-src="https://picsum.photos/id/11/10/6"
            ></v-img>
          </v-avatar>
          <v-badge v-if="item.isVip" color="blue" content="VIP" class="ml-2" />
        </template>

        <!-- Actions -->
        <template v-slot:item.actions="{ item }">
          <v-btn small color="primary" @click="getCustomersDetails(item)">
            <v-icon left>mdi-eye</v-icon> View
          </v-btn>
          <v-btn small color="orange" @click="openEditDialog(item)">
            <v-icon left>mdi-pencil</v-icon> Edit
          </v-btn>
          <v-btn small color="red" @click="deleteCustomer(item.id)">
            <v-icon left>mdi-delete</v-icon> Delete
          </v-btn>
        </template>
      </v-data-table>
       </v-card>

      <!-- Customer Details Dialog -->
<v-dialog v-model="customerDialog" width="500">
  <v-card class="bg-black text-white"> <!-- Black background and white text -->
    <v-card-title class="text-h5 pink">
      <v-icon>mdi-information</v-icon>
      <v-spacer></v-spacer>
      Customer Details
      <v-spacer></v-spacer>
      <v-btn icon @click="customerDialog = false">
        <v-spacer></v-spacer>
        <!--Edit Delete Customer-->
        
        <v-icon>mdi-close</v-icon>
        
      </v-btn>
    </v-card-title>

    <!-- Center the image -->
    <v-row class="d-flex justify-center">

      <v-col cols="12" md="6" class="d-flex justify-center">
        <v-img
          max-height="200"
          max-width="200"
          :src="customerPhoto"
          contain
        ></v-img>
      </v-col>
    </v-row>

    <v-card-subtitle class="text-center mt-2">
      <strong>{{ customerName }}</strong>
    </v-card-subtitle>

    <v-card-text class="text-center">
      <p><strong>Email:</strong> {{ customerEmail }}</p>
      <p><strong>Phone:</strong> {{ customerPhone }}</p>
      <p><strong>Age:</strong> {{ customerAge }}</p>
    </v-card-text>

    <v-card-actions>
      <v-spacer></v-spacer>
      <v-btn color="primary" text @click="customerDialog = false">Close</v-btn>
    </v-card-actions>
  </v-card>
</v-dialog>

   <!--createdialog--> 
<v-dialog v-model="createDialog" width="500">
  <v-card style="background-color: black; color: white;">
    <v-card-title class="d-flex align-center justify-space-between">
      <span>
        <v-icon>mdi-account</v-icon> Create Customer
      </span>
      <v-btn @click="createDialog = false" icon>
        <v-icon color="white">mdi-close</v-icon>
      </v-btn>
    </v-card-title>

    <v-card-text>

      <v-form class="mt-5">
        <v-text-field label="Name" v-model="customerName" outlined></v-text-field>
        <v-text-field label="Email" v-model="customerEmail" outlined></v-text-field>
        <v-text-field label="Contact Number" v-model="customerPhone" outlined></v-text-field>
        <v-textarea label="Address"  v-model=" customerAddress" outlined rows="2"></v-textarea>
        <v-text-field label="Age" type="number" v-model="customerAge" outlined></v-text-field>
        <v-checkbox label="IS VIP" v-model= "isVip" color="pink"></v-checkbox>
      </v-form>
    </v-card-text>
    <v-divider></v-divider>

    <v-card-actions>
      <v-btn color="primary" @click="createCustomer">Save</v-btn>
    </v-card-actions>
  </v-card>
</v-dialog>


      <!-- Edit Customer Dialog -->
      <v-dialog v-model="editDialog" width="500">
        <v-card>
          <v-card-title>
            <v-icon class="mr-2">mdi-pencil</v-icon>
            Edit Customer
            <v-spacer></v-spacer>
            <v-btn icon @click="editDialog = false">
              <v-icon>mdi-close</v-icon>
            </v-btn>
          </v-card-title>
          <v-card-text>
            <v-text-field v-model="editForm.name" label="Name" outlined />
            <v-text-field v-model="editForm.email" label="Email" outlined />
            <v-text-field v-model="editForm.phone" label="Phone" outlined />
            <v-text-field v-model="editForm.address" label="Address" outlined />
            <v-text-field
              v-model="editForm.age"
              label="Age"
              outlined
              type="number"
            />
            <v-switch v-model="editForm.isVip" label="VIP Customer" />
          </v-card-text>
          <v-card-actions>
            <v-btn color="primary" @click="saveEdit">Save</v-btn>
            <v-spacer></v-spacer>
            <v-btn text @click="editDialog = false">Cancel</v-btn>
          </v-card-actions>
        </v-card>
      </v-dialog>
    </v-col>
  </v-row>
</template>

<script>
export default {
  name: "IndexPage",
  data() {
    return {
      headers: [
        { text: "Photo", value: "profilePicture" },
        { text: "Name", value: "name" },
        { text: "Email", value: "email" },
        { text: "Phone", value: "phone" },
        { text: "Address", value: "address" },
        { text: "Age", value: "age" },
        { text: "Status", value: "isVip" },
        { text: "Actions", value: "actions", sortable: false },
      ],
      customers: [],
      loading: true,
      search: "",
      itemsPerPage: 10,

      customerDialog: false,
      createDialog: false,
      customerName: "",
      customerEmail: "",
      customerPhone: "",
      customerAddress: "",
      customerAge: 0,
      customerPhoto: "",
      isVip: false,
      valid: true,

      editDialog: false,
      editForm: {
        id: null,
        name: "",
        email: "",
        phone: "",
        address: "",
        age: 0,
        isVip: false,
      },
    };
  },
  computed: {
    filteredCustomers() {
      if (!this.search) return this.customers;
      const term = this.search.toLowerCase();
      return this.customers.filter(
        (c) =>
          c.name.toLowerCase().includes(term) ||
          c.email.toLowerCase().includes(term) ||
          c.phone.toLowerCase().includes(term)
      );
    },
  },
  methods: {
    getCustomers() {
      this.loading = true;
      this.$axios
        .get("/customers")
        .then((res) => {
          this.customers = res.data;
        })
        .catch((err) => {
          console.error(err);
        })
        .finally(() => {
          this.loading = false;
        });
    },

    getCustomersDetails(item) {
      this.customerName = item.name;
      this.customerEmail = item.email;
      this.customerPhone = item.phone;
      this.customerAge = item.age;
      this.customerPhoto = item.profilePicture;
      this.customerDialog = true;
    },

    createCustomer() {
      const payload = {
        name: this.customerName,
        email: this.customerEmail,
        phone: this.customerPhone,
        address: this.customerAddress,
        age: this.customerAge,
        isVip: this.isVip,
      };

      this.$axios
        .post("/customers", payload)
        .then(() => {
          alert("Customer created successfully!");
          this.createDialog = false;
          this.getCustomers();

          // Clear form
          this.customerName = "";
          this.customerEmail = "";
          this.customerPhone = "";
          this.customerAddress = "";
          this.customerAge = 0;
          this.isVip = false;
        })
        .catch((error) => {
          console.error("Error creating customer:", error);
          alert("Failed to create customer.");
        });
    },

    openEditDialog(item) {
      this.editForm = { ...item };
      this.editDialog = true;
    },

    saveEdit() {
      this.$axios
        .put(`/customers/${this.editForm.id}`, this.editForm)
        .then(() => {
          alert("Successfully updated!");
          this.editDialog = false;
          this.getCustomers();
        })
        .catch((err) => {
          console.error(err);
          alert("Error updating customer.");
        });
    },

    deleteCustomer(id) {
      if (confirm("Are you sure you want to delete this customer?")) {
        this.$axios
          .delete(`/customers/${id}`)
          .then(() => {
            alert("Customer deleted successfully!");
            this.getCustomers();
          })
          .catch((err) => {
            console.error(err);
            alert("Error deleting customer.");
          });
      }
    },
  },
  mounted() {
    this.getCustomers();
  },
};
</script>